# Research: sources/linux/arch/powerpc/include/asm/fixmap.h

## Purpose
Defines PowerPC fixed virtual-address slots used for early boot mappings, temporary kernel mappings, and a few SoC-specific permanent windows. It is the architecture layer behind compile-time virtual addresses whose physical targets are installed later.

## Important APIs/Data Structures
- `enum fixed_addresses` enumerates permanent slots and boot-time bitmap slots.
- `__set_fixmap(enum fixed_addresses idx, phys_addr_t phys, pgprot_t flags)` maps or unmaps a fixed slot.
- `FIXADDR_START`, `FIXMAP_ALIGNED_SIZE`, and `FIXMAP_PTE_SIZE` derive the fixmap virtual range.

## Control Flow
- Configuration options decide which slots exist, especially `CONFIG_HIGHMEM`, `CONFIG_PPC_8xx`, and `CONFIG_PPC_83xx`.
- Callers choose a slot, then `__set_fixmap()` bounds-checks it with `BUILD_BUG_ON` or `WARN_ON`.
- Nonzero protections route to `map_kernel_page()`, while a zero protection value routes to `unmap_kernel_page()`.

## Dependencies
- Pulls in page-table definitions from `linux/pgtable.h`, `asm/page.h`, and generic helpers from `asm-generic/fixmap.h`.
- Highmem builds also depend on `linux/threads.h` and `asm/kmap_size.h`.

## Integration Points
- Highmem temporary mappings use the `FIX_KMAP_*` range.
- Early debug and IMMR mappings depend on these slots during low-level platform bring-up.
- VM and page-table code consume the derived size macros when reserving fixmap PTE space.

## Risks
- Wrong slot math can overlap vmalloc or break early boot address assumptions.
- PPC32 SoC-specific IMMR alignment requirements are easy to violate if new slots are inserted carelessly.
- Mapping with incorrect cache attributes can cause device or debug failures that only appear very early.

## Test/Build Signals
- `BUILD_BUG_ON()` enforces fixmap size and constant-index bounds at compile time.
- `WARN_ON()` catches dynamic out-of-range slot use at runtime.
- Regressions typically appear in early boot, highmem map/unmap paths, or SoC IMMR initialization.
