# Research: sources/linux/include/linux/lockd/bind.h

## Purpose
Declares the lockd binding visible to NFS server and client code. It provides the interface for NLM host lifecycle, RPC client access, file open/close callbacks, and cluster failover unlock helpers.

## Important APIs/Data Structures
`struct nlmsvc_binding` contains `fopen` and `fclose` callbacks used for lockd-to-nfsd communication. `struct nlmclnt_initdata` describes an NLM client host. `struct nlmclnt_operations` lets callers hook request allocation, unlock preparation, and release. Extern APIs include `nlmclnt_init`, `nlmclnt_done`, `nlmclnt_rpc_clnt`, `nlmclnt_shutdown_rpc_clnt`, `nlmclnt_proc`, `lockd_up`, `lockd_down`, `nlmsvc_unlock_all_by_sb`, and `nlmsvc_unlock_all_by_ip`.

## Control Flow
NFS code starts lockd with `lockd_up`, initializes hosts with `nlmclnt_init`, sends lock requests through `nlmclnt_proc`, and tears down with `nlmclnt_done`/`lockd_down`. Server-side file access is delegated through `nlmsvc_ops`.

## Dependencies
Forward-declares file lock, NFS file handle, RPC, net, credential, and superblock structures to avoid broad includes.

## Integration Points
Bridges lockd with NFS server exports, NFS client RPC processing, network namespaces, credentials, and cluster failover cleanup.

## Risks
Callback lifetime and reference counting are caller-sensitive, especially `nlmclnt_alloc_call` and `nlmclnt_release_call`. Unlock prepare callbacks can sleep the RPC task and must coordinate with RPC restart behavior.

## Test/Build Signals
Build coverage comes from NFS lockd client/server configurations. Runtime signals include successful NLM lock/unlock RPCs, lockd module reference behavior, and failover unlock cleanup by superblock or server address.
