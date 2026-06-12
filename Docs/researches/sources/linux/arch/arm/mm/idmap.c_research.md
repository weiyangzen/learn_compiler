# Research: sources/linux/arch/arm/mm/idmap.c

## Purpose
- Builds and activates the static identity-mapped page tables used for reboot/soft-reset paths where the CPU must execute code with virtual equals physical mappings.

## Important APIs/Data Structures
- Global outputs `idmap_pgd` and `arch_phys_to_idmap_offset`.
- Page-table construction helpers `idmap_add_pmd`, `idmap_add_pud`, and `identity_mapping_add`.
- Init hook `init_static_idmap` and runtime switch helper `setup_mm_for_reboot`.

## Control Flow
- `init_static_idmap` allocates a dedicated PGD, maps the `__idmap_text_start`..`__idmap_text_end` region with section mappings, and flushes outer cache state if the hardware is not LPAE.
- Helper routines descend the page-table hierarchy and populate PMD/PUD entries differently for LPAE versus classic ARM descriptor formats, preserving preexisting kernel-image PMDs when necessary.
- `setup_mm_for_reboot` switches the CPU to the identity PGD, flushes branch predictor state, and flushes the TLB when ASIDs are in play so the reset path cannot collide with prior virtual translations.

## Dependencies
- Uses ARM page-table allocators and descriptor macros from `asm/idmap.h`, `asm/pgalloc.h`, `asm/cputype.h`, `asm/hwcap.h`, and `asm/system_info.h`.
- Depends on linker-provided idmap text symbols and `init_mm`.

## Integration Points
- Called during early boot to prepare a safe reboot path before normal runtime.
- Consumed by reset/reboot code that needs deterministic execution after turning the MMU off or switching page tables.

## Risks
- Identity maps run at the most fragile point in system control flow; wrong alignment, wrong permissions, or incomplete flushes can leave reboot paths dead.
- LPAE and non-LPAE paths differ materially, so fixes must be validated against both descriptor formats.

## Test/Build Signals
- Boot logs print the identity-map address range and can warn on allocation failure.
- Runtime failure usually appears only during soft reboot or kexec-like transitions.
