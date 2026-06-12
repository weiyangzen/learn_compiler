# Research: sources/linux/net/netfilter/nf_hooks_lwtunnel.c

## Purpose
`nf_hooks_lwtunnel.c` exposes a sysctl-controlled static branch for enabling Netfilter hooks on lightweight tunnel paths.

## Important APIs/data structures
- `nf_hooks_lwtunnel_sysctl_handler()` is the exported sysctl handler.
- `nf_hooks_lwtunnel_get()` reads the static branch state.
- `nf_hooks_lwtunnel_set()` enables the branch but refuses to disable it once enabled.
- `nf_lwtunnel_sysctl_table` registers `net/netfilter/nf_hooks_lwtunnel`.

## Control flow
Reads return `1` if the static key is enabled and `0` otherwise. Writes are validated through `proc_dointvec_minmax()` against zero/one bounds. A write of `1` enables the static branch; a later write of `0` returns `-EBUSY` if the branch is already enabled. Per-net init registers a sysctl table, duplicating the table for non-init namespaces, and per-net exit unregisters and frees any duplicate.

## Dependencies
The file depends on `CONFIG_SYSCTL`, lwtunnel Netfilter static key declarations, per-net sysctl registration, and `nf_internals.h` for init/fini prototypes.

## Integration points
Netfilter core initialization calls `netfilter_lwtunnel_init()` and cleanup calls `netfilter_lwtunnel_fini()` when lightweight tunnel support is enabled. Other code reads the static branch to decide whether lwtunnel hooks are active.

## Risks
The branch is intentionally one-way after enablement; user space might expect toggling but receives `-EBUSY` on disable. Non-init netns table duplication must be freed using the sysctl header's `ctl_table_arg`. The stub build path must remain consistent when sysctl support is disabled.

## Test/build signals
Build signals include sysctl-enabled and sysctl-disabled configurations. Runtime checks should read and write `/proc/sys/net/netfilter/nf_hooks_lwtunnel`, verify min/max validation, and confirm disabling after enabling fails with `-EBUSY`.
