# Research: sources/linux/arch/arm/lib/uaccess_with_memcpy.c

## Purpose
- Supplies a large-copy alternative for `arm_copy_to_user()` and `arm_clear_user()` that pins writable mappings and then uses fast memcpy/memset primitives under temporary uaccess enablement.

## Important APIs/Data Structures
- Key C entry points include arm_clear_user, test_size_treshold.
- Important file-local types include struct page.

## Control Flow
- Small copies stay on the standard assembly path, while larger writes loop page by page: pin the destination PTE or huge PMD, touch-fault it if needed, temporarily enable uaccess, then issue `__memcpy()` or `__memset()` and return the uncopied residue.
- Initialization registration appears through subsys_initcall(test_size_treshold);.

## Dependencies
- Direct dependencies include linux/kernel.h, linux/ctype.h, linux/uaccess.h, linux/rwsem.h, linux/mm.h, linux/sched.h, linux/hardirq.h, linux/gfp.h, linux/highmem.h, linux/hugetlb.h, asm/current.h, asm/page.h.
- Relies on MM page-table walkers, `uaccess_save_and_enable()`, and the assembly `__copy_to_user_std`/`__clear_user_std` entry points.

## Integration Points
- Overrides the public `arm_copy_to_user()` and `arm_clear_user()` implementations when `CONFIG_UACCESS_WITH_MEMCPY` is enabled from the ARM lib Makefile.

## Risks
- The optimized path touches page tables directly and temporarily broadens access, so stale PTE assumptions or locking mistakes can turn into security-sensitive user-copy bugs.

## Test/Build Signals
- Initialization visibility comes from subsys_initcall(test_size_treshold);.
