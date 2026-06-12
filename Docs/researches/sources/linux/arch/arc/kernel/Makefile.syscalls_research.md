# Research: sources/linux/arch/arc/kernel/Makefile.syscalls

## Purpose
Declares ARC syscall ABI variants to the generic syscall-table generation machinery.

## Important APIs/Data Structures
- The file is mostly build or ABI metadata rather than a function-heavy implementation unit.

## Control Flow
The file is intentionally tiny: it extends `syscall_abis_32` with ARC-specific ABI tags such as `time32`, `renameat`, `stat64`, and `rlimit`.

## Dependencies
- Consumed by the generic syscall generation scripts during kernel build.

## Integration Points
Consumed by the kernel syscall build system when generating ARC syscall wrappers and tables.

## Risks
ABI tags must stay in sync with userspace expectations and the actual wrappers available in ARC code; a mismatch produces syscall numbering or compatibility issues.

## Test/Build Signals
Pure build-time metadata. Breakage shows up during syscall table generation rather than at runtime.
