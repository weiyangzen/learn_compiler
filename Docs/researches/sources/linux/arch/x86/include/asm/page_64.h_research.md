# Research: sources/linux/arch/x86/include/asm/page_64.h

## Purpose
Provides x86-64 inline helpers for translating kernel virtual addresses to physical addresses, clearing page ranges efficiently, and selecting the largest safe userspace address limit.

## Important APIs/Data Structures
- `__phys_addr_nodebug()` and `__phys_addr_symbol()` compute physical addresses from kernel virtual or linked symbol addresses using `phys_base`, `__START_KERNEL_map`, and `KERNEL_IMAGE_SIZE`.
- `clear_pages()` is the main performance-sensitive helper here: it unpoisons KMSAN metadata first and then uses `ALTERNATIVE_2(...)` to select between `__clear_pages_unrolled`, `rep stosq`, and `rep stosb`.
- `clear_page()` is a thin one-page wrapper, while `copy_page()` is declared as the matching page-copy primitive.
- `task_size_max()` uses `alternative_io(...)` plus `X86_FEATURE_LA57` to switch between 47-bit and 56-bit canonical user-address ceilings.

## Control Flow
The only executable flow is inside the inline helpers. Address translation subtracts `__START_KERNEL_map` and conditionally adds either `phys_base` or the page-offset delta; page clearing first performs KMSAN cleanup and then dispatches to a CPU-feature-selected asm sequence; user-limit selection is patched by the alternatives framework.

## Dependencies
- Includes: `<asm/page_64_types.h>`, `<asm/cpufeatures.h>`, `<asm/alternative.h>`, `<linux/kmsan-checks.h>`, `<linux/mmdebug.h>`.
- Configuration gates visible in this header: `CONFIG_DEBUG_VIRTUAL`, `CONFIG_X86_VSYSCALL_EMULATION`.
- Externally supplied state or entry points referenced directly: `extern unsigned long max_pfn`, `extern unsigned long phys_base`, `extern unsigned long page_offset_base`, `extern unsigned long vmalloc_base`, `extern unsigned long vmemmap_base`, `extern unsigned long direct_map_physmem_end`.
- Callable surface visible from this header includes `__phys_addr`, `VIRTUAL_BUG_ON`, `__clear_pages_unrolled`, `KCFI_REFERENCE`, `kmsan_unpoison_memory`, `clear_pages`, `copy_page`, `KCFI_REFERENCE`.

## Integration Points
- Consumed by page-table, direct-map, and memory-initialization code that needs fast virtual-to-physical translation without dragging in slower debug checks.
- Tied to CPU feature setup because `X86_FEATURE_REP_GOOD`, `X86_FEATURE_ERMS`, and `X86_FEATURE_LA57` determine the patched fast paths.

## Risks
- Any bug in `__phys_addr*()` corrupts direct-map assumptions and can turn a valid kernel pointer into a bogus PFN.
- The inline asm path in `clear_pages()` depends on exact clobber modeling; weakening the constraints can miscompile register usage around the embedded `call`.

## Test/Build Signals
- Build coverage should include x86-64 with and without `CONFIG_DEBUG_VIRTUAL`, and with feature combinations that toggle ERMS and 5-level paging.
- Runtime problems tend to appear as early page-clear corruption, broken symbol translation, or impossible userspace mmap limits.
- This header contains inline assembly or alternatives machinery, so objtool/assembler coverage matters in addition to C compilation.
