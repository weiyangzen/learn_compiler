# Research: sources/linux/arch/parisc/kernel/sys_parisc.c

## Purpose
Collects PARISC-specific syscall wrappers and mmap placement rules, preserving historical ABI quirks where necessary.

## Important APIs/Data Structures
- Functions: `calc_max_stack_size()`, `mmap_upper_limit()`, `sys_truncate64()`, `sys_ftruncate64()`, `sys_fcntl64()`, `parisc_personality()`, `FIX_O_NONBLOCK()`, `parisc_timerfd_create()`, `parisc_eventfd2()`, `parisc_userfaultfd()`, `parisc_pipe2()`, `parisc_inotify_init1()`, `parisc_madvise()`.
- Key data structures: `enum mmap_allocation_direction`, `struct mm_struct`, `struct vm_area_struct`, `struct vm_unmapped_area_info`.
- Notable macros/constants: `GET_FILP_PGOFF`, `STACK_SIZE_DEFAULT`, `O_NONBLOCK_OLD`, `O_NONBLOCK_MASK_OUT`.

## Control Flow
The mmap helpers calculate stack-based limits and cache-color alignment before calling the generic unmapped-area allocator. Wrapper syscalls mostly rebuild 64-bit quantities from split arguments or translate legacy PARISC flag values before delegating to generic kernel implementations.

## Dependencies
- Direct header dependencies include `<linux/uaccess.h>`, `<asm/elf.h>`, `<linux/file.h>`, `<linux/fs.h>`, `<linux/linkage.h>`, `<linux/mm.h>`, `<linux/mman.h>`, `<linux/sched/signal.h>`.
- Also depends on nearby PARISC assembly/C code honoring the same register, frame, or symbol conventions.

## Integration Points
- Integrates with neighboring PARISC files through direct symbol references and shared ABI/layout assumptions.

## Risks
- Legacy O_NONBLOCK and MADV translations are ABI-compatibility code; removing them breaks older binaries even if the generic kernel behavior is correct.
- Cache-color-aware mmap placement is subtle and tied to PARISC `SHM_COLOUR` assumptions.
- This code depends on exact PARISC register, memory-layout, or firmware assumptions rather than portable kernel defaults.
- Many behaviors are controlled through local constants such as `GET_FILP_PGOFF`, `STACK_SIZE_DEFAULT`, `O_NONBLOCK_OLD`, `O_NONBLOCK_MASK_OUT`, so table or mask drift can be high impact.

## Test/Build Signals
- Primary build signal is successful compilation and linkage into the PARISC kernel or vDSO image.
- No dedicated self-tests are defined inside this file; validation is mainly runtime behavior in the architecture paths it serves.
