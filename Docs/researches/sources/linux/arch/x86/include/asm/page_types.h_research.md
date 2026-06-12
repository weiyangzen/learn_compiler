# Research: sources/linux/arch/x86/include/asm/page_types.h

## Purpose
Supplies the common x86 page-mask and page-size definitions that sit above the 32-bit/64-bit layout split and below generic memory-management code.

## Important APIs/Data Structures
- `PHYSICAL_PAGE_MASK`, `PHYSICAL_PMD_PAGE_MASK`, and `PHYSICAL_PUD_PAGE_MASK` normalize page-aligned PFN masks across PAE, non-PAE, and x86-64.
- `HPAGE_SHIFT`, `HPAGE_SIZE`, `HPAGE_MASK`, and `HUGETLB_PAGE_ORDER` define the PMD-sized hugepage contract used throughout x86 MM.
- `LOAD_PHYSICAL_ADDR` and `__START_KERNEL` describe where the kernel image is expected to live physically and virtually.
- `get_max_mapped()`, `pfn_range_is_mapped()`, `devmem_is_allowed()`, and `initmem_init()` are the public hooks that tie the constants to runtime MM setup and policy.

## Control Flow
There is little algorithmic flow here beyond the `CONFIG_DYNAMIC_PHYSICAL_MASK` split. Most consumers treat the macros as constants and use the exported helpers to ask whether the early direct map covers a PFN range.

## Dependencies
- Includes: `<linux/const.h>`, `<linux/types.h>`, `<linux/mem_encrypt.h>`, `<vdso/page.h>`, `<asm/page_64_types.h>`, `<asm/page_32_types.h>`.
- Configuration gates visible in this header: `CONFIG_PHYSICAL_START`, `CONFIG_PHYSICAL_ALIGN`, `CONFIG_X86_64`, `CONFIG_DYNAMIC_PHYSICAL_MASK`.
- Externally supplied state or entry points referenced directly: `extern phys_addr_t physical_mask`, `extern int devmem_is_allowed(unsigned long pagenr)`, `extern unsigned long max_low_pfn_mapped`, `extern unsigned long max_pfn_mapped`, `extern void initmem_init(void)`.
- Callable surface visible from this header includes `devmem_is_allowed`, `pfn_range_is_mapped`, `initmem_init`.

## Integration Points
- This is the bridge between architecture-specific page-layout headers and generic MM code that expects `PAGE_OFFSET`, hugepage sizes, and physical-mask helpers.
- The `vdso/page.h` include makes the layout visible to vDSO-facing code as well as the core kernel.

## Risks
- A wrong physical-mask derivation can poison page-table PFN extraction, direct-map checks, and device-memory access policy.
- Because generic MM code consumes these macros heavily, subtle changes here fan out into hugepages, devmem, vmalloc, and boot-time memory mapping.

## Test/Build Signals
- Useful coverage includes builds for both x86_32 and x86_64 plus configurations with dynamic physical masks.
- Runtime issues often show up in devmem policy, hugepage alignment, or direct-map boundary calculations.
