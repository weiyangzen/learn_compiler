# Research: sources/linux/lib/sys_info.c

## Purpose
`sys_info.c` implements a configurable diagnostic dump facility. It parses named diagnostic categories into a bitmask, optionally exposes a sysctl for the default kernel mask, and dispatches selected system-information dump actions.

## Important APIs/Data Structures
- `si_names[]` maps bit positions to string names such as `tasks`, `mem`, `timers`, `locks`, `ftrace`, `all_bt`, and `blocked_tasks`.
- `kernel_si_mask` stores the default mask used when callers pass zero.
- `sys_info_parse_param()` parses comma-separated names.
- `sysctl_sys_info_handler()` handles sysctl read/write when `CONFIG_SYSCTL` is enabled.
- `sys_info()` invokes the selected dump actions.

## Control Flow
Parsing repeatedly splits the input string with `strsep(",", ...)`, finds each token with `match_string()`, and sets matching bits. Sysctl writes use `proc_dostring()` into a temporary string, parse it, and update the global mask with `WRITE_ONCE()`. Sysctl reads reconstruct a comma-separated string from the current mask and pass it to `proc_dostring()`. `sys_info()` substitutes `kernel_si_mask` for a zero argument, then calls `show_state()`, `show_mem()`, timer list dump, lock dump, ftrace dump, all-CPU backtrace, or blocked-task state filtering based on bits.

## Dependencies
The file depends on sysctl, console/diagnostic dump APIs, ftrace, NMI backtrace support, scheduler debug state, string helpers, bitops, cleanup-managed allocation, and `linux/sys_info.h`.

## Integration Points
Kernel code can call `sys_info(mask)` directly for emergency diagnostics. With sysctl enabled, administrators can set `/proc/sys/kernel/kernel_sys_info` to define default categories for callers that pass zero.

## Risks
The global mask is intentionally unsynchronized except for READ/WRITE_ONCE, so concurrent sysctl updates can race but remain word-atomic. Unknown names are ignored rather than reported, which can hide typos. Some dump actions are heavyweight and may be unsafe or noisy in sensitive contexts.

## Test/Build Signals
Build coverage differs with `CONFIG_SYSCTL`. Runtime tests should parse valid, invalid, empty, and comma-heavy strings; verify sysctl readback formatting; and invoke each diagnostic bit in a controlled kernel environment. No direct selftest appears in this subset.
