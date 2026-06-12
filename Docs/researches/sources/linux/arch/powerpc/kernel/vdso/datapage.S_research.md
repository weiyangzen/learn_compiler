# Research: sources/linux/arch/powerpc/kernel/vdso/datapage.S

## Purpose
This file provides small vDSO accessor functions for the shared datapage: one returns the syscall availability bitmap and another returns the timebase frequency.

## Important APIs/Data Structures
- `__kernel_get_syscall_map(unsigned int *syscall_count)` returns a pointer into `vdso_u_arch_data`.
- `__kernel_get_tbfreq()` returns `CFG_TB_TICKS_PER_SEC`.
- Offsets such as `CFG_SYSCALL_MAP32`, `CFG_SYSCALL_MAP64`, and `CFG_TB_TICKS_PER_SEC` are consumed from the datapage layout.

## Control Flow
Each entry uses `get_datapage` to find the mapped datapage, optionally stores an output count, then returns either the selected syscall-map pointer or the timebase-frequency value.

## Dependencies
- vDSO datapage macros and generated offsets.
- `NR_syscalls` from the architecture UAPI headers.

## Integration Points
- User-space runtimes can inspect syscall presence without trapping to the kernel.
- The backing bitmaps are filled by `vdso_setup_syscall_map()` in `vdso.c`.

## Risks
- These functions are ABI-visible and small enough that any offset mistake directly breaks user-mode probing.
- 32-bit and 64-bit maps differ, so mixed-ABI support depends on selecting the correct offset.

## Test/Build Signals
- Exported in both vDSO linker scripts.
- Validation is indirect through libc/runtime consumers using the datapage and through correct syscall-map population during boot.
