# Research: sources/linux/arch/sh/include/uapi/asm/stat.h

## Purpose
Defines part of the SH userspace ABI surface. The constants and structure layouts in this header are consumed by libc, debuggers, tracers, or applications and therefore must stay stable across kernel updates.

## Important APIs/Data Structures
- Macro `#define __ASM_SH_STAT_H`.
- Macro `#define STAT64_HAS_BROKEN_ST_INO	1`.
- Macro `#define STAT_HAVE_NSEC 1`.
- Declaration `struct __old_kernel_stat {`.
- Declaration `struct stat {`.
- Declaration `struct stat64 {`.

## Control Flow
There is no imperative runtime flow here, but the declaration order is itself control data: trap handlers, signal code, or syscall marshaling logic serialize register and structure fields exactly in the layout defined by this header.

## Dependencies
- Userspace tooling depends on the exact numeric values and field layout exposed here.

## Integration Points
- Visible outside the kernel through exported UAPI headers.

## Risks
This header is ABI-sensitive. Reordering fields, changing numeric constants, or narrowing types would break userspace expectations even if the kernel still builds.

## Test/Build Signals
- Build signal is successful UAPI header export and clean compilation of consumers that include the SH asm headers.
- Runtime signal comes from syscalls, ptrace, signals, or ioctls observing the expected ABI shape.
