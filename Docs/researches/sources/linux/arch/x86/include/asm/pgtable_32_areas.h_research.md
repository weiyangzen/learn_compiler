# Research: sources/linux/arch/x86/include/asm/pgtable_32_areas.h

## Purpose
Defines the 32-bit kernel virtual-address subregions such as vmalloc, PKMAP, LDT, and CPU entry area placement.

## Important APIs/Data Structures
- `VMALLOC_OFFSET`, `VMALLOC_START`, and `VMALLOC_END` describe the post-lowmem vmalloc hole and range.
- `CPU_ENTRY_AREA_BASE`, `CPU_ENTRY_AREA_PAGES`, and `LDT_BASE_ADDR` place the CPU entry area and per-process LDT mapping beneath fixmap.
- `PKMAP_BASE`, `LAST_PKMAP`, `MODULES_VADDR`, `MODULES_END`, and `MAXMEM` describe the remaining fixed layout slices used by highmem, modules, and maximum directly usable memory.
- `__vmalloc_start_set` exposes whether high-memory discovery has made the vmalloc start address valid yet.

## Control Flow
Mostly compile-time layout math. `CONFIG_X86_PAE` changes `LAST_PKMAP`, and `CONFIG_HIGHMEM` decides whether `VMALLOC_END` stops below PKMAP or directly below the LDT area.

## Dependencies
- Includes: `<asm/cpu_entry_area.h>`.
- Configuration gates visible in this header: `CONFIG_X86_PAE`, `CONFIG_HIGHMEM`.
- Externally supplied state or entry points referenced directly: `extern bool __vmalloc_start_set; /* set once high_memory is set */`.

## Integration Points
- Consumed by vmalloc, kmap/highmem, CPU entry area, module placement, and fixmap-related 32-bit code.

## Risks
- These region boundaries must not overlap. A seemingly minor arithmetic change can collide vmalloc, PKMAP, LDT, or CPU entry mappings.

## Test/Build Signals
- Coverage should include highmem and non-highmem 32-bit builds as well as PAE/non-PAE variants.
