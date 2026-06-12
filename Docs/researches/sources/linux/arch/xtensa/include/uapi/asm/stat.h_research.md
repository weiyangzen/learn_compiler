# Research: sources/linux/arch/xtensa/include/uapi/asm/stat.h

## Purpose
- Defines Xtensa's 32-bit and 64-bit userspace file-status structures.

## Important APIs/Data Structures
- `STAT_HAVE_NSEC`, `struct stat`, and `struct stat64` with Xtensa field widths and timestamp-nanosecond slots.

## Control Flow
- This header fixes the exact memory layout that `stat`-family syscalls expose to userspace.

## Dependencies
- No strong local dependencies beyond standard scalar types.

## Integration Points
- Used by VFS syscall wrappers, libc, and any application that consumes `struct stat` on Xtensa.

## Risks
- Field-width changes or padding mistakes are classic ABI regressions that break existing binaries quietly.

## Test/Build Signals
- Build signal is successful UAPI compilation and syscall wrapper generation.
