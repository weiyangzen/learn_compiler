# Research: sources/linux/include/linux/sunrpc/debug.h

## Purpose
Provides SUNRPC debug macros, global debug masks, sysctl/debugfs registration hooks, and no-op fallbacks when debug support is disabled.

## Important APIs/data structures
`rpc_debug`, `nfs_debug`, `nfsd_debug`, `nlm_debug`, `dprintk()`, `dprintk_rcu()`, `dfprintk()`, `dfprintk_rcu()`, and debugfs/sysctl registration helpers are the main interfaces.

## Control flow
With `CONFIG_SUNRPC_DEBUG`, macros test facility bits and route output to `trace_printk()` or `printk()`. RCU variants take an RCU read lock around printing. Without debug support, expressions are type-checked through `no_printk()` where applicable and registration helpers become no-ops.

## Dependencies
Depends on UAPI debug facility bits, printk or trace printk, RCU for RCU-safe prints, debugfs, sysctl, and RPC client/transport forward declarations.

## Integration points
Used across SUNRPC, NFS, NFSD, and NLM code for conditional diagnostics and per-client/per-transport debugfs entries.

## Risks
Debug statements can expose timing or sensitive names and can perturb performance. RCU-only data must use the RCU macro. Facility names must match UAPI masks.

## Test/build signals
Builds with debug on/off, debugfs directory creation/removal, sysctl mask changes, and absence of lockdep RCU warnings from debug prints are useful signals.
