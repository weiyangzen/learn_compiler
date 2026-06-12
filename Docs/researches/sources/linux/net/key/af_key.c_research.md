# Research: sources/linux/net/key/af_key.c

## Purpose

`af_key.c` implements Linux PF_KEYv2 sockets for IPsec key management. It exposes the `PF_KEY` raw socket family, translates PF_KEY Security Association Database and Security Policy Database messages to XFRM state/policy operations, and registers as an `xfrm_mgr` so XFRM can notify key managers about SA, policy, acquire, NAT mapping, flush, and migration events.

The file is explicitly legacy-facing: module init prints a deprecation warning that PF_KEY is scheduled for removal in 2027. It nevertheless remains a full userspace compatibility layer over the XFRM subsystem.

## Important APIs and Data Structures

- `struct netns_pfkey` stores each network namespace's PF_KEY socket hlist and socket count.
- `struct pfkey_sock` extends `struct sock` with registered SA-type bits, promiscuous mode, dump walker state, and a per-socket dump mutex.
- `pfkey_create()`, `pfkey_release()`, `pfkey_sendmsg()`, and `pfkey_recvmsg()` implement the `proto_ops` for `PF_KEY`.
- `parse_exthdrs()` validates PF_KEY extension lengths, duplicate extension types, address lengths, security context lengths, and key lengths.
- `pfkey_msg2xfrm_state()` and `__pfkey_xfrm_state2msg()` convert between `sadb_*` messages and `struct xfrm_state`.
- `pfkey_spdadd()`, `pfkey_spddelete()`, `pfkey_spdget()`, `pfkey_spddump()`, and policy conversion helpers map PF_KEY SPD messages to `struct xfrm_policy`.
- `pfkey_funcs[]` dispatches supported PF_KEY message types such as `SADB_GETSPI`, `SADB_ADD`, `SADB_DELETE`, `SADB_REGISTER`, `SADB_FLUSH`, `SADB_DUMP`, `SADB_X_SPD*`, and `SADB_X_MIGRATE`.
- `pfkeyv2_mgr` registers callbacks for XFRM notifications, acquire, policy compilation, NAT mapping, migration, and liveness checks.

## Control Flow

Socket creation requires `CAP_NET_ADMIN`, `SOCK_RAW`, and protocol `PF_KEY_V2`. Created sockets are inserted into the per-net PF_KEY socket hlist under `pfkey_mutex`; release removes the socket, orphans it, waits for RCU readers, and drops the final reference. The destructor terminates any active dump walk and decrements the namespace socket count.

Send starts in `pfkey_sendmsg()`: it rejects unsupported flags and oversized messages, copies the user message into an SKB, validates the base `sadb_msg`, takes `net->xfrm.xfrm_cfg_mutex`, and calls `pfkey_process()`. `pfkey_process()` first mirrors the raw message to promiscuous listeners, parses all extension headers, then dispatches to the function table. On error, `pfkey_sendmsg()` tries to send a PF_KEY error response back to the sender.

SA commands look up or allocate XFRM state objects. `SADB_GETSPI` finds an acquire state and allocates an SPI in the requested range. `SADB_ADD` and `SADB_UPDATE` build an `xfrm_state`, initialize algorithms, lifetimes, addresses, mode, reqid, security context, and NAT-T template, then call `xfrm_state_add()` or `xfrm_state_update()`. Delete/get/flush commands translate lookup keys from PF_KEY extensions and call XFRM deletion, response, or flush helpers.

Policy commands create or select XFRM policies from PF_KEY address and policy extensions. `parse_ipsecrequests()` fills XFRM templates, generating reqids when needed, while `pfkey_xfrm_policy2msg()` serializes policy selectors, lifetimes, policy metadata, templates, and security contexts back into PF_KEY format. Dumps use XFRM walk state stored in `pfkey_sock::dump` and are throttled by receive-buffer pressure.

XFRM-to-PF_KEY notifications flow through `pfkeyv2_mgr`. XFRM events are converted to PF_KEY message types, serialized into SKBs, and broadcast to all or registered PF_KEY sockets. ACQUIRE messages include address, policy, algorithm proposal, and security context data; NAT-T mapping and optional migration messages have dedicated serializers.

## Dependencies

The implementation depends on Linux socket, SKB, procfs, namespace, capability, RCU, mutex, and module APIs. Its main subsystem dependency is XFRM: state/policy allocation, lookup, update, delete, walks, algorithm descriptors, key manager registration, audit hooks, acquire state, migrate, and security hooks. It conditionally depends on IPv6, procfs, `CONFIG_NET_KEY_MIGRATE`, and LSM XFRM security contexts.

## Integration Points

`sock_register(&pfkey_family_ops)` exposes `PF_KEY` sockets. `register_pernet_subsys(&pfkey_net_ops)` creates per-net PF_KEY state and optional `/proc/net/pfkey`. `xfrm_register_km(&pfkeyv2_mgr)` connects the file to XFRM's key manager callbacks. Userspace key managers such as legacy `setkey`-style tools interact through PF_KEYv2 messages, while the kernel XFRM engine calls back through `pfkeyv2_mgr`.

## Risks

PF_KEY parsing is length-sensitive and alignment-sensitive; extension validation is the primary protection against out-of-bounds reads, duplicate extensions, malformed sockaddr payloads, invalid key lengths, and bad security contexts. Message conversion spans many protocol dialect quirks, including KAME compatibility, overloaded compression/encryption IDs, NAT-T extensions, zero/infinite lifetime translation, and optional IPv6 support.

Dump state is asynchronous and coupled to receive-buffer accounting; incorrect locking or cleanup can leak walker state or SKBs. Broadcast fanout clones SKBs to sockets under RCU, so socket lifetime and backpressure behavior are critical. Policy and SA operations mutate high-impact IPsec state, requiring capability checks, namespace correctness, LSM checks, and XFRM mutex serialization. The deprecation warning is also a maintenance risk signal: behavior should be preserved for compatibility, but new feature work should avoid expanding PF_KEY dependence.

## Test and Build Signals

Build signals include successful compilation with and without `CONFIG_IPV6`, `CONFIG_PROC_FS`, `CONFIG_NET_KEY_MIGRATE`, and XFRM security support. Runtime signals include creating `PF_KEY` raw sockets only with `CAP_NET_ADMIN`, correct error replies for malformed PF_KEY messages, successful SA add/update/delete/get/dump/flush through XFRM, policy add/delete/get/dump/flush behavior, ACQUIRE and EXPIRE notifications reaching registered sockets, and clean `/proc/net/pfkey` output per namespace. Stress tests should watch for SKB leaks, dump lock contention, XFRM reference leaks, and RCU/socket lifetime warnings.
