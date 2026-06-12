# Research: sources/linux/arch/arm64/mm/kasan_init.c

## Purpose
This file sets up ARM64 KASAN shadow memory for generic and software-tag modes. It installs a minimal early shadow, later replaces it with fully populated shadow mappings for the kernel, linear map, modules, and vmalloc space, and bridges the transition safely while instrumented code is already executing.

## Important APIs/Data Structures
- Allocation helpers: `kasan_alloc_zeroed_page()` and `kasan_alloc_raw_page()` allocate page-table pages and backing shadow pages from memblock.
- Hierarchical population helpers: `kasan_pte_offset()`, `kasan_pmd_offset()`, `kasan_pud_offset()`, `kasan_p4d_offset()`, and `kasan_*_populate()`.
- `kasan_early_init()` installs the initial zero-shadow mapping.
- `kasan_init_shadow()` performs the full remap using `tmp_pg_dir`.
- `kasan_populate_early_vm_area_shadow()` extends shadow coverage for vmalloc/module areas when needed.
- Key static data: `tmp_pg_dir`, early shadow tables/pages referenced by symbol, and temporary cloned next-level tables.

## Control Flow
- Early boot calls `kasan_early_init()`, which ensures alignment assumptions and maps the full shadow region to a single zero page.
- Later `kasan_init()` runs:
  1. `kasan_init_shadow()` clones enough of `swapper_pg_dir` into `tmp_pg_dir`,
  2. switches TTBR1 to the temporary copy,
  3. clears the old shadow region from the real swapper tables,
  4. populates real shadow for the kernel image, PAGE_END-to-modules gap, vmalloc/module space, and each memblock memory range,
  5. restores early shadow PTEs as read-only zero-page mappings,
  6. switches TTBR1 back to `swapper_pg_dir`,
  7. initializes per-task depth and generic KASAN runtime.
- VMALLOC shadow can be extended later by `kasan_populate_early_vm_area_shadow()`.

## Dependencies
- KASAN core, memblock, MMU context, page-table construction, and section symbols.
- ARM64 TTBR replacement through `cpu_replace_ttbr1()`.
- NUMA awareness via `early_pfn_to_nid()`.

## Integration Points
- Relies on early shadow symbols defined elsewhere in the ARM64 KASAN setup.
- Works directly against `swapper_pg_dir`, so it is tightly coupled to the ARM64 kernel page-table layout.
- Hands off to generic KASAN with `kasan_init_generic()` after the architecture-specific shadow is ready.

## Risks
- This code runs while instrumentation may already depend on shadow memory, so the temporary page-table switch is critical; mistakes can crash very early.
- Root-level alignment corner cases require cloning shared next-level tables; paging-level changes can silently invalidate those assumptions.
- It assumes memblock allocations below `MAX_DMA_ADDRESS` and panics on failure, so low-memory pressure during boot is fatal.
- Shadow population spans kernel, modules, vmalloc, and all memblock ranges; omissions become hard-to-debug false negatives or faults.

## Test/Build Signals
- Compile-time checks validate KASAN shadow geometry and alignment.
- Panic-on-allocation-failure is a strong runtime signal that this path is not optional for enabled modes.
- The file is compiled only for `CONFIG_KASAN_GENERIC` or `CONFIG_KASAN_SW_TAGS`, which is the primary build gate.
- Successful TTBR switching and shadow remap are mostly visible indirectly through later KASAN reports not crashing immediately at boot.
