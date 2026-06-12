# Research: sources/linux/arch/arm/probes/kprobes/checkers.h

## Purpose
This header defines the checker-layer interface shared by the ARM and Thumb kprobe decode pipeline. It declares stack-usage checker callbacks, the stack-use action enum, and the exported checker arrays that ISA-specific action tables attach to decode.

## Important APIs/Data Structures
- Function declarations for stack-use callbacks such as `checker_stack_use_none`, `checker_stack_use_unknown`, and the immediate/STM variants.
- The anonymous `STACK_USE_*` enum defines the action IDs used by stack-analysis mini decode tables.
- `stack_check_actions[]` is declared as the dispatch table that maps those IDs to decoder callbacks.
- `arm_stack_checker[]`, `arm_regs_checker[]`, `t32_stack_checker[]`, and `t16_stack_checker[]` are the externally visible checker arrays consumed by decode.

## Control Flow
This file does not execute logic, but it establishes the two-stage checker control flow:
1. an ISA-specific checker array selects which action kinds need extra metadata computation;
2. stack-related checkers may run a second decode table that uses `STACK_USE_*` action IDs to route into `stack_check_actions[]`.

## Dependencies
- `decode.h` for `probes_check_t`, `decode_checker`, and decode action types.
- Linux kernel type headers.
- Build-time `CONFIG_THUMB2_KERNEL` for conditional declarations and enum layout.

## Integration Points
- `checkers-common.c` implements the stack-use callbacks and `stack_check_actions`.
- `checkers-arm.c` and `checkers-thumb.c` implement the exported checker arrays declared here.
- `actions-arm.c` and `actions-thumb.c` expose these arrays to `core.c` through their `kprobes_*_checkers` exports.

## Risks
- The `STACK_USE_*` enum layout differs between Thumb2 and non-Thumb2 builds. Any code that assumes stable numeric values across configurations would be wrong.
- The header leaves the Thumb2 `#else` block empty for ARM checker declarations, reflecting mutually exclusive build composition; consumers must honor that split.

## Test/Build Signals
- Build configuration determines which checker arrays are available, and the Makefile mirrors that choice.
- The presence of separate checker arrays for stack and register analysis in ARM builds matches the metadata used by the optimization path and test coverage logic.
