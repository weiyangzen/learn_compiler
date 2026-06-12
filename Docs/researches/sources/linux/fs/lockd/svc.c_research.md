# Research: sources/linux/fs/lockd/svc.c

## Purpose
`svc.c` is the central server lifecycle and RPC dispatch unit for the Linux NLM/lockd service. It creates and destroys the `svc_serv`, starts the single lockd kernel thread, binds UDP/TCP listeners for IPv4 and IPv6, manages per-network-namespace grace periods, exposes module/sysctl/netlink configuration, and wires the NLM program versions into the SUNRPC service layer.

## Important APIs/Data Structures
Key exported APIs are `lockd_up()` and `lockd_down()`, used by NFS server/client code to acquire and release the lockd service, and `nlmsvc_dispatch()`, used by NLM versions to decode, execute, and encode RPC procedures. `lockd_nl_server_set_doit()` and `lockd_nl_server_get_doit()` expose per-net lockd parameters through generic netlink.

Important state includes `nlmsvc_mutex`, `nlmsvc_users`, `nlmsvc_serv`, global module parameters `nlm_grace_period`, `nlm_timeout`, `nlm_udpport`, and `nlm_tcpport`, and the exported `nlmsvc_ops` binding used to call back into NFSD-provided file open/close operations. Per-net state is reached through `lockd_net_id` and `struct lockd_net`, including listener user counts, grace work, ports, and `lockd_manager`.

## Control Flow
Startup enters `lockd_up()`, takes `nlmsvc_mutex`, calls `lockd_get()` to allocate `svc_serv` with `svc_create()`, starts one service thread with `svc_set_num_threads()`, and registers address notifiers. `lockd_up_net()` then binds the service into the target namespace, creates UDP and TCP listeners using `make_socks()`, and starts a grace period via `set_grace_period()`.

The `lockd()` thread loops until `svc_thread_should_stop()`, first retrying blocked lock work with `nlmsvc_retry_blocked()` and then receiving RPC work with `svc_recv()`. Shutdown unwinds blocked state, host state, grace-period work, and service transport state. RPC dispatch is generic: `nlmsvc_dispatch()` calls the selected procedure's decode function, invokes `pc_func`, drops replies when asked, and encodes successful responses.

## Dependencies
This file depends on SUNRPC service APIs, network namespace infrastructure, IPv4/IPv6 address notifiers, generic netlink, sysctl, and lock manager grace APIs. Internal lockd dependencies include `lockd.h`, `netns.h`, `procfs.h`, `netlink.h`, version descriptors from `svcproc.c`/`svc4proc.c`, host shutdown helpers, and blocked-lock retry helpers from `svclock.c`.

## Integration Points
The `nlmsvc_program` advertises NLM program number, version table, authentication callback, request initialization, and rpcbind behavior to SUNRPC. `lockd_authenticate()` shares authentication class `"nfsd"` and treats callbacks specially so procedure handlers can resolve hosts themselves. Address notifiers age temporary transports when local addresses go down. Netlink and sysctl/module parameters converge on the same grace and port configuration, with init-net updates mirrored into legacy globals.

## Risks
The service has nested global and per-net lifetime counts; mismatched `lockd_up()`/`lockd_down()` calls can trigger `BUG()` in `lockd_down_net()`. Listener creation failure destroys all transports for the namespace, so error unwinding must stay exact. Grace-period timing combines per-net values and global `nlm_timeout`; invalid ranges are guarded in sysctl/module/netlink paths. Callback authentication is intentionally permissive until handler-level host checks, making procedure validation important.

## Test/Build Signals
Build coverage requires `CONFIG_LOCKD`, optionally `CONFIG_LOCKD_V4`, `CONFIG_SYSCTL`, `CONFIG_IPV6`, and generic netlink support. Useful runtime signals are successful `lockd_up()`/`lockd_down()` users, `/proc/sys/fs/nfs/nlm_*` sysctls, generic netlink get/set operations, listener creation on configured TCP/UDP ports, and absence of WARNs from `lockd_exit_net()` about lingering grace or NSM state.
