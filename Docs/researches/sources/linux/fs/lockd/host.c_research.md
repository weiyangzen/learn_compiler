# Research: sources/linux/fs/lockd/host.c

## Purpose
This file manages the shared lockd peer host cache for both client and server personalities. It allocates, looks up, references, binds, rebinds, garbage-collects, and destroys `nlm_host` objects and coordinates reboot notifications with client/server resource cleanup.

## Important APIs/Data Structures
Important APIs include `nlmclnt_lookup_host()`, `nlmclnt_release_host()`, `nlmclnt_shutdown_rpc_clnt()`, `nlmsvc_lookup_host()`, `nlmsvc_release_host()`, `nlm_bind_host()`, `nlm_rebind_host()`, `nlm_get_host()`, `nlm_host_rebooted()`, `nlm_shutdown_hosts_net()`, and `nlm_shutdown_hosts()`. Host caches are `nlm_client_hosts[]` and `nlm_server_hosts[]`, protected by `nlm_host_mutex`.

## Control Flow
Client and server lookup hash peer addresses, search matching namespace/address/protocol/version/source-address state, reuse matching hosts, or allocate a new host with an NSM handle. `nlm_bind_host()` lazily creates a SUNRPC client with lockd program/version parameters, hard retry for client-side calls, optional non-privileged ports, and optional source address. UDP hosts are periodically forced to rebind. Server host GC marks resources, sweeps expired unused hosts, and destroys those with a single reference.

## Dependencies
The file depends on SUNRPC client/service address helpers, net namespaces, NSM monitor handles from `mon.c`, lockd service resource functions, client recovery from `clntlock.c`, credentials, IPv4/IPv6 address helpers, and jiffies-based expiry.

## Integration Points
NFS client setup calls `nlmclnt_lookup_host()` through `clntlock.c`. Server NLM request handling calls `nlmsvc_lookup_host()`. `clntproc.c` and server blocked-lock code bind RPC clients through `nlm_bind_host()`. NSM reboot callbacks call `nlm_host_rebooted()` to free server resources and trigger client reclaim.

## Risks
The host cache combines reference counting with mark-and-sweep server GC; missed resource marking can destroy active server hosts. Host identity differs between client and server and includes namespace, transport, version, address, and for server hosts source address. `nlmclnt_shutdown_rpc_clnt()` must synchronize cancellation with host destruction. Reboot handling loops while dropping the host table lock, so state counters prevent repeated processing.

## Test/Build Signals
Build coverage requires lockd, SUNRPC, net namespace support, and NSM helpers. Runtime signals include host reuse for identical peers, new hosts for distinct transports/versions/namespaces, successful RPC client autobind/rebind, server host GC after expiry, and correct client reclaim/server cleanup after statd reboot notification.
