# Research: sources/linux/net/netfilter/ipvs/ip_vs_app.c

## Purpose
This file implements IPVS application-helper registration, per-net helper lists, connection binding/unbinding, TCP sequence adjustment for payload-mangling helpers, packet hook dispatch, and `/proc/net/ip_vs_app` listing.

## Important APIs/Data Structures
It exports `register_ip_vs_app`, `unregister_ip_vs_app`, and `register_ip_vs_app_inc`. `struct ip_vs_app` instances are copied into per-net app lists and per-protocol incarnations. `__ip_vs_app_mutex` serializes app registration. Per-connection helper state is attached through `cp->app`, `cp->app_data`, `ip_vs_seq in_seq/out_seq`, and helper callbacks such as `pkt_in`, `pkt_out`, `bind_conn`, `unbind_conn`, and `done_conn`.

## Control Flow
Registration copies an app into `ipvs->app_list`, increments the IPVS use count, and later creates protocol/port incarnations through `ip_vs_app_inc_new`. Incarnations are registered with the selected `ip_vs_protocol` app hooks and released via protocol `unregister_app` plus RCU freeing. Connection construction calls `ip_vs_bind_app`; destruction calls `ip_vs_unbind_app`. Packet input/output dispatch checks `cp->app`, handles TCP specially by making the TCP header writable, fixes sequence/ack numbers, invokes helper callbacks, and records payload length deltas.

## Dependencies
The file depends on IPVS core declarations in `net/ip_vs.h`, module references, net namespaces, TCP/skb helpers, procfs/seq_file when enabled, mutexes, RCU, and protocol app registration hooks.

## Integration Points
Protocol modules call app registration for helpers such as FTP. `ip_vs_conn.c` binds apps when a connection is created or rebound to a destination. Procfs exposes registered incarnations with protocol, port, use count, and name.

## Risks
Sequence adjustment must stay consistent in both directions after helpers rewrite packet payload. Module reference counts and incarnation `usecnt` must pair exactly or helpers can unload while in use. App unregister assumes no incarnations remain attached to services and asks callers to synchronize RCU.

## Test/Build Signals
Build with `CONFIG_IP_VS` and helper configs such as `IP_VS_FTP`. Test app register/unregister, duplicate name rejection, per-net cleanup, `/proc/net/ip_vs_app`, TCP helper payload growth/shrink, sequence correction in both directions, and module unload after RCU grace.
