# Research: sources/linux/tools/testing/shared/linux/kernel.h

## Purpose
Provides a userspace-compatible subset of `<linux/kernel.h>` facilities and logging macros for shared tests.

## Important APIs/Data Structures
Includes kernel and libc helper headers, defines `printk`, `pr_err`, `pr_info`, `pr_debug`, `pr_cont`, `schedule`, `PAGE_SHIFT`, and export/per-cpu placeholders.

## Control Flow
Kernel code compiled in userspace includes this header to get common macros mapped to standard output or no-op behavior.

## Dependencies
Depends on local compiler, err, bitops, log2, and kernel helper shims plus libc string/stdio/limits.

## Integration Points
Core compatibility layer for shared kernel data-structure tests.

## Risks
No-op scheduling/export macros can hide behavior that matters in-kernel; logging severity is simplified to userspace printing.

## Test/Build Signals
Broad build success of shared tests indicates this compatibility header remains adequate.
