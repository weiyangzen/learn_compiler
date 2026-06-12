# Research: sources/linux/arch/x86/include/asm/page_32_types.h

## Purpose
Defines the 32-bit x86 virtual-memory layout constants that drive the user/kernel split, stack sizing, physical-address mask width, and the upper bound used when placing the kernel image.

## Important APIs/Data Structures
- `__PAGE_OFFSET`, `TASK_SIZE`, `STACK_TOP`, and `DEFAULT_MAP_WINDOW` pin the canonical 3G/1G split used by 32-bit user mappings.
- `THREAD_SIZE`, `IRQ_STACK_SIZE`, and `N_EXCEPTION_STACKS` size the low-level stacks consumed by entry code and interrupt handling.
- `__PHYSICAL_MASK_SHIFT` and `__VIRTUAL_MASK_SHIFT` switch between 32-bit and PAE semantics; the PAE path deliberately uses a 52-bit mask to keep PROT_NONE inversion safe for guests.
- The runtime-facing exports are small but important: `__VMALLOC_RESERVE`, `sysctl_legacy_va_layout`, and `find_low_pfn_range()` feed early memory-layout decisions.

## Control Flow
This header is mostly declarative. The only real branch is the `CONFIG_X86_PAE` split, which changes physical-mask semantics before any consumers in common paging code derive PFN masks or swap encodings.

## Dependencies
- Includes: `<linux/const.h>`.
- Configuration gates visible in this header: `CONFIG_VMSPLIT_2G`, `CONFIG_HIGHMEM4G`, `CONFIG_PAGE_OFFSET`, `CONFIG_X86_PAE`.
- Externally supplied state or entry points referenced directly: `extern unsigned int __VMALLOC_RESERVE`, `extern int sysctl_legacy_va_layout`, `extern void find_low_pfn_range(void)`.
- Callable surface visible from this header includes `find_low_pfn_range`.

## Integration Points
- Consumed by common x86 page headers to derive `PAGE_OFFSET`, `PHYSICAL_PAGE_MASK`, and kernel-image placement limits.
- Referenced by 32-bit boot and MM code that computes low-PFN coverage, vmalloc reserve, and legacy address-space layout behavior.

## Risks
- Changing offsets or mask widths ripples directly into linker placement, vmalloc sizing, highmem coverage, and KASLR load-range assumptions.
- The PAE mask comments matter: simplifying them can break inverted `PROT_NONE` encodings used when guest-visible host bits must remain set.

## Test/Build Signals
- Relevant build coverage comes from 32-bit x86 configurations, especially both `CONFIG_X86_PAE=y` and `CONFIG_X86_PAE=n`.
- Boot-time failures would usually show up as bad low-memory discovery, broken vmalloc ranges, or impossible kernel placement rather than a compile error.
