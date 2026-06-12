# Research: sources/linux/tools/testing/selftests/filesystems/wrappers.h

## Purpose
Supplies raw syscall wrappers and fallback constants for modern mount API operations used by filesystem selftests on systems whose libc/kernel headers may lag.

## Important APIs/Data Structures
Defines inline `sys_fsopen()`, `sys_fsconfig()`, `sys_fsmount()`, `sys_mount()`, `sys_move_mount()`, and `sys_open_tree()`, plus compatibility constants for mount IDs, move-mount flags, open-tree flags, and architecture syscall numbers.

## Control Flow
Each wrapper directly calls `syscall()` with the relevant `__NR_*` number. Preprocessor branches provide syscall numbers for alpha, MIPS ABI variants, and generic architectures.

## Dependencies
Uses Linux mount/type headers and `sys/syscall.h`. Some constants assume `O_CLOEXEC` is visible through includers.

## Integration Points
Included by filesystem tests that exercise the new mount API without depending on libc wrappers.

## Risks
Hard-coded syscall numbers can become incomplete for new architectures. Missing transitive includes for flags can break stricter compilation contexts.

## Test/Build Signals
Successful build indicates the local architecture preprocessor path is valid; runtime signals are syscall return values and errno from consuming tests.
