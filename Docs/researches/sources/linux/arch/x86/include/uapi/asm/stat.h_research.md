# Research: sources/linux/arch/x86/include/uapi/asm/stat.h

## Purpose
Defines the x86 ABI layouts for `struct stat`, `struct stat64`, and legacy `__old_kernel_stat`, including per-ABI padding rules.

## Important APIs/Data Structures
Key interfaces are the various `struct stat` forms, `STAT_HAVE_NSEC`, `STAT64_HAS_BROKEN_ST_INO`, and padding helpers `INIT_STRUCT_STAT_PADDING` / `INIT_STRUCT_STAT64_PADDING`.

## Control Flow
No local logic beyond padding macros. The kernel fills these structures on stat-family syscalls, and userspace interprets them according to the target ABI’s exact field widths and padding.

## Dependencies
Includes `asm/posix_types.h`.

## Integration Points
A central filesystem UAPI contract for libc and compatibility syscall layers across 32-bit and 64-bit x86.

## Risks
Very ABI-sensitive. Field sizes, ordering, and padding must remain stable or file metadata reads become corrupted for userspace, particularly in compat cases.

## Test/Build Signals
Build signal is successful compilation of syscall wrappers and libc headers. Runtime signal is correct `stat`/`fstat` results across ABIs.
