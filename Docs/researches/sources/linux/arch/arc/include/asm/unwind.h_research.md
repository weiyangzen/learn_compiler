# Research: sources/linux/arch/arc/include/asm/unwind.h

## Purpose
Declares ARC DWARF2 unwinding state and helper hooks, with no-op fallbacks when unwinding support is disabled.

## Important APIs/Data Structures
- The file is mostly build or ABI metadata rather than a function-heavy implementation unit.

## Control Flow
Under `CONFIG_ARC_DW2_UNWIND`, the header defines the synthetic register frame, stack-limit rules, and APIs for built-in and module unwind tables. Without it, the API compiles away.

## Dependencies
- Includes: <linux/sched.h>

## Integration Points
Used by stack tracing, module loading, setup initialization, and perf callchain support. The unwind-table hooks connect directly to `module.c`.

## Risks
Frame interpretation depends on ABI details such as frame pointers, stack limits, and register numbering. Module unwind metadata must be registered and removed exactly once.

## Test/Build Signals
Relevant when `CONFIG_ARC_DW2_UNWIND` is enabled; exercised by dump-stack, perf callchains, and module unwind registration.
