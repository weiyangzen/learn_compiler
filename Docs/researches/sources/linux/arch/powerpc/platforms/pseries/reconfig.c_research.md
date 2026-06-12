# Research: sources/linux/arch/powerpc/platforms/pseries/reconfig.c

## Purpose
This file implements the legacy `/proc/powerpc/ofdt` write interface for dynamic Open Firmware tree changes on pseries. It parses a compact command language for adding/removing nodes and properties and applies those changes to the live device tree.

## Important APIs/Data Structures
- Node operations: `pSeries_reconfig_add_node()` and `pSeries_reconfig_remove_node()`.
- Parser helpers: `parse_next_property()`, `new_property()`, and `parse_node()`.
- Command executors: `do_add_node()`, `do_remove_node()`, `do_add_property()`, `do_remove_property()`, and `do_update_property()`.
- `ofdt_write()`: procfs entry point guarded by lockdown policy.

## Control Flow
`proc_ppc64_create_ofdt()` creates a write-only proc file during pseries device init. Writes first pass `security_locked_down(LOCKDOWN_DEVICE_TREE)`, then copy the user buffer, split off the operation keyword, and dispatch to the corresponding executor. Add-node builds a reverse-linked property list from the raw buffer and then calls `of_attach_node()`. Remove-node refuses nodes with children. Property add/remove/update parse a phandle-prefixed node reference and then call the relevant OF helper; `update_property()` special-cases SLB-size updates to notify MMU code.

## Dependencies
It depends on the live OF core, procfs, lockdown security hooks, and local OF helper functions such as `pseries_of_derive_parent()`. The interface predates the cleaner in-kernel DLPAR wrappers noted in the file comment.

## Integration Points
The direct integration point is privileged user space writing to `/proc/powerpc/ofdt`. The indirect integration point is the OF reconfiguration notifier chain, which other pseries subsystems use to react when nodes are attached or detached.

## Risks
This is a privileged binary-ish parser with manual string/token handling, so malformed input can easily yield `-EINVAL` and deserves careful auditing. It is intentionally legacy and “yucky” per the file comment. Property lists are manually allocated and freed, making partial-failure cleanup important. The interface is also disabled by kernel lockdown policy.

## Test/Build Signals
The proc entry created by `machine_device_initcall` is the main runtime signal. There are no selftests, and validation usually comes from DLPAR tooling or controlled writes to `/proc/powerpc/ofdt` under a privileged test environment. Lockdown rejection is also a meaningful behavior check.
