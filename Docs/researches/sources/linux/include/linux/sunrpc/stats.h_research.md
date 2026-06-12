# Research: sources/linux/include/linux/sunrpc/stats.h

## Purpose
Declares legacy SUNRPC client and server aggregate statistics and procfs registration helpers.

## Important APIs/data structures
`struct rpc_stat` tracks client network/RPC/auth counters; `struct svc_stat` tracks server network/RPC/auth/client error counters. Procfs APIs initialize, register, unregister, zero, and display stats, with no-op stubs when procfs is disabled.

## Control flow
RPC client/server code increments counters during network and RPC processing. Procfs registration exposes the counters for user inspection, and unregister paths remove entries during teardown.

## Dependencies
Depends on procfs, seq files, RPC program/service metadata, net namespaces, and `CONFIG_PROC_FS`.

## Integration points
Used by NFS, NFSD, lockd, and generic SUNRPC proc reporting.

## Risks
Counters are coarse and unsigned; callers must update the correct protocol/error bucket. Procfs-disabled builds must tolerate NULL registration results.

## Test/build signals
Builds with procfs on/off, `/proc/net/rpc/*` output, counter changes under RPC traffic and error injection, and service teardown are relevant signals.
