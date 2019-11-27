# Marking socket in NetCHASM

## Introduction
This feature is introduced in NetCHASM to mark the health checking sockets. This feature is currently only available only for HTTP/HTTPS check types.

## How To
### 1. Config changes
The configs follow the similar structure as specified in the [check-conf-sample.yaml](https://github.com/yahoo/NetCHASM/blob/master/check-conf-sample.yaml). 
```yaml
-   name: hostGroup1.hm.foo.com
    check-type: http-mark
    check-info: /status.html
    host:
        - host1.hm.foo.com
        - host2.hm.foo.com
```
The check type can be **http-mark, https-mark or https-mark-no-peer-check** 

This creates Host Group with default no marking. In order to mark the hosts we need to use **hm_command** utility.  

### 2. Marking host 
**Set a Mark**

Setting a mark to a IP address

`hm_command sethostmark <HOSTGROUP-NAME> <HOSTNAME> <IP-ADDRESS> <VALUE1> <VALUE2> ...`

For example based on the above config. Assuming host1.hm.foo.com resolved to 127.0.0.1

`hm_command sethostmark hostGroup1.hm.foo.com host1.hm.foo.com 127.0.0.1 45 46 47`

**Retrieve a mark**

Retrieving the set mark for a host

`hm_command gethostmark <HOSTGROUP-NAME> <HOSTNAME> <IP-ADDRESS>`

Example 

`hm_command gethostmark hostGroup1.hm.foo.com host1.hm.foo.com 127.0.0.1`

This would print the value 45

**Removing a mark**

To removing the set mark 

`hm_command removehostmark <HOSTGROUP-NAME> <HOSTNAME> <IP-ADDRESS> <VALUE1> <VALUE2> ...`

Example

`hm_command removehostmark hostGroup1.hm.foo.com host1.hm.foo.com 127.0.0.1 45 46`
This would remove the mark 45 and 46 on the Host/IP. The mark 47 would continue to health check.


## Important Note
The host group name we provide in the **hm_command** utility is just to identify health checking parameters of the host/ip. Any host will same health checking parameters will also be set. NetCHASM does aggregated health checks. Health checks are aggregated based on _check-type, check-info, port_

**Example**
```
-   name: hostGroup1.hm.foo.com
    check-type: http-mark
    check-info: /status.html
    host:
        - host1.hm.foo.com
        - host2.hm.foo.com
```

```
-   name: hostGroup2.hm.foo.com
    check-type: http-mark
    check-info: /status.html
    host:
        - host1.hm.foo.com
```
In the above example even if the mark hostgroup **hostGroup1.hm.foo.com**, host **host1.hm.foo.com** for a particular IP. The same mark would apply for **host1.hm.foo.com** in **hostGroup2.hm.foo.com** for the same IP. 
