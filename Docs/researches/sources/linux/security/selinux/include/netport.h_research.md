# Research: sources/linux/security/selinux/include/netport.h

## Purpose
`netport.h` declares the SELinux network-port SID cache interface. It maps transport protocol and port number to SIDs for socket and packet permission checks.

## Important APIs/Data Structures
The APIs are `sel_netport_flush()` and `sel_netport_sid(u8 protocol, u16 pnum, u32 *sid)`. The related data structure is `struct netport_security_struct` in `objsec.h`, containing SID, port, and protocol.

## Control Flow
Socket bind/connect and packet paths call `sel_netport_sid()` to resolve a protocol/port label. `sel_netport_flush()` invalidates cached results on policy reset.

## Dependencies
The header depends on `<linux/types.h>`.

## Integration Points
`hooks.c` uses port SIDs in TCP/UDP/SCTP/other socket checks, name-bind/name-connect checks, and packet-level enforcement. The AVC reset network callback flushes this table.

## Risks
Protocol and port byte-order conventions must be consistent between callers and implementation. Policy reload without flushing would leave stale port labels. Protocols with no meaningful port must avoid accidental lookups.

## Test/Build Signals
Signals include SELinux network policy tests for bind/connect by port, policy reload flush behavior, IPv4/IPv6 socket coverage, and AVC logs showing expected port-label decisions.
