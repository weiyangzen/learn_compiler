# Research: sources/linux/net/8021q/vlanproc.h

## Purpose
This header declares the VLAN procfs integration points and supplies no-op replacements when procfs is disabled.

## Important APIs/data structures
- With `CONFIG_PROC_FS`, it declares `vlan_proc_init()`, `vlan_proc_cleanup()`, `vlan_proc_add_dev()`, and `vlan_proc_rem_dev()`.
- Without procfs, macros return success or do nothing so callers do not need conditional code.

## Control flow
There is no runtime flow in the header. Compile-time configuration chooses either real functions implemented in `vlanproc.c` or no-op stubs used by `vlan.c`.

## Dependencies
The real declarations depend on `struct net` and `struct net_device` declarations being available to callers. The no-op branch depends only on macro substitution.

## Integration points
`vlan.c` includes this header for per-net proc setup and per-device proc entry updates. `vlan_dev.c` includes it for access to the proc dent in VLAN private data indirectly through shared definitions.

## Risks
Stubs must preserve success semantics so VLAN creation does not fail when procfs is disabled. The macro for `vlan_proc_add_dev()` intentionally consumes its argument to avoid unused warnings.

## Test/build signals
Build both `CONFIG_PROC_FS=y` and `CONFIG_PROC_FS=n` configurations. In the disabled case, VLAN creation should still succeed and no proc entry code should be linked.
