# Research: sources/linux/arch/x86/mm/pgtable_32.c

## Purpose
This file contains 32-bit x86 page-table helpers and early-parameter parsing specific to the 32-bit virtual layout, especially direct kernel PTE installation and vmalloc/top-of-address-space sizing.

## Important APIs/data structures
- `set_pte_vaddr()` walks the kernel page tables rooted at `swapper_pg_dir`, updates the leaf PTE for a virtual address, and flushes that single kernel TLB entry.
- `__VMALLOC_RESERVE` stores the configured vmalloc reservation size.
- `__FIXADDR_TOP` exports the top fixmap address for 32-bit.
- `parse_vmalloc()` handles `vmalloc=` early boot configuration.
- `parse_reservetop()` handles `reservetop=` to carve out high virtual space for a hypervisor.

## Control flow
- `early_param("vmalloc", parse_vmalloc)` adjusts the vmalloc area before full MM initialization.
- `early_param("reservetop", parse_reservetop)` reserves a top-of-address-space hole and reinitializes early ioremap.
- Runtime users call `set_pte_vaddr()` to mutate an existing kernel mapping and immediately flush the single kernel address from the TLB.

## Dependencies
- Depends on `swapper_pg_dir`, fixmap helpers, and TLB flush infrastructure.
- Uses `memparse()` for command-line parsing and `reserve_top_address()` from `pgtable.c`.

## Integration points
- `pgtable.c` references shared top-address reservation concepts, but this file owns the 32-bit parsing hooks and exports.
- Fixmap and early ioremap consumers depend on the `__FIXADDR_TOP` and `reservetop` behavior defined here.

## Risks
- The page-table walk in `set_pte_vaddr()` assumes the upper levels are already present; missing entries trigger `BUG()`.
- Early command-line sizing directly changes the 32-bit kernel virtual layout and can interact badly with hypervisors or constrained address space.

## Test/build signals
- Build applies only to 32-bit x86 configurations.
- Runtime signals are early-boot layout changes and any `BUG()` from malformed kernel page-table state during `set_pte_vaddr()`.
