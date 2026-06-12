# Research: sources/linux/tools/sched_ext/include/scx/user_exit_info.h

## Purpose
This userspace header reads and reports exit information produced by sched_ext BPF programs. It also duplicates minimal exit-code masks so loaders can decide whether to restart after hotplug or other system actions.

## Important APIs/Data Structures
Important macros are `UEI_SET_SIZE()`, `UEI_EXITED()`, and `UEI_REPORT()`. It defines `enum scx_exit_code`, `enum uei_ecode_mask`, and helpers `UEI_ECODE_USER`, `UEI_ECODE_SYS_RSN`, `UEI_ECODE_SYS_ACT`, and `UEI_ECODE_RESTART`.

## Control Flow
`UEI_SET_SIZE()` sizes the dump buffer according to `struct_ops.exit_dump_len` or the default. `UEI_EXITED()` atomically reads `kind` to detect BPF exit. `UEI_REPORT()` prints any debug dump, prints the exit reason and message, and returns the exit code to the caller.

## Dependencies
It depends on `user_exit_info_common.h`, userspace `RESIZE_ARRAY()`, skeleton map/data naming conventions, and stdio/stdbool.

## Integration Points
All userspace sched_ext loaders use `UEI_SET_SIZE()` through `SCX_OPS_LOAD()`, poll with `UEI_EXITED()`, and report with `UEI_REPORT()` before destroying the skeleton.

## Risks
The macros rely on generated skeleton field names for `data`, `rodata`, and resized dump sections. `UEI_REPORT()` prints to stderr and returns an exit code but does not itself decide whether to restart.

## Test/Build Signals
Runtime success is visible as `EXIT: reason (msg)` and optional `DEBUG DUMP` output. Hotplug restart decisions are validated by loaders checking `UEI_ECODE_RESTART()`.
