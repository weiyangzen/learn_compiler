# Research: sources/linux/arch/mips/include/asm/vdso/gettimeofday.h

## Purpose
Holds the MIPS VDSO-side time-query helpers and syscall fallback conventions. It defines which VDSO entry points exist and how the arch passes time data and clobber lists into inline syscall fallbacks.

## Important APIs/Data Structures
Key structs: `struct __kernel_old_timeval`, `struct timezone`, `struct __kernel_timespec`, `struct old_timespec32`, `struct vdso_time_data`. Prominent macros/constants: `VDSO_HAS_CLOCK_GETRES`, `VDSO_SYSCALL_CLOBBERS`, `__arch_vdso_hres_capable`, `__arch_get_vdso_u_time_data`.

## Control Flow
Control flow branches between VDSO high-resolution reads and fallback syscalls. Compile-time constants such as `VDSO_HAS_CLOCK_GETRES` and helper macros decide whether the fast path is legal and how to obtain the arch VDSO time-data pointer.

## Dependencies
Direct dependencies: `asm/vdso/vdso.h`, `asm/clocksource.h`, `asm/unistd.h`, `asm/vdso.h`. These includes show whether the header is binding to generic kernel helpers, other MIPS arch contracts, or exported uapi definitions.

## Integration Points
Used by MIPS VDSO C code and depends on the arch `vdso.h`, syscall numbers, clocksource definitions, and the shared VDSO datapage layout.

## Risks
ABI sensitive. Wrong clobber lists or datapage assumptions break userspace directly and are difficult to patch around once shipped.

## Test/Build Signals
Build behavior depends on `CONFIG_CSRC_R4K`, `CONFIG_CLKSRC_MIPS_GIC`. The file is mostly declarative and is centered on exported types rather than callable code paths.
