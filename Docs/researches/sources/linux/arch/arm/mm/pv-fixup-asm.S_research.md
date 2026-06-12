# Research: sources/linux/arch/arm/mm/pv-fixup-asm.S

## Purpose
This file provides `lpae_pgtables_remap_asm`, an identity-mapped assembly routine used to relocate LPAE page tables and TTBR physical addresses safely during Keystone 2 style physical-address remapping.

## Important APIs/Data Structures
- The sole exported routine is `lpae_pgtables_remap_asm` in `.idmap.text`.
- It uses constants such as `L1_ORDER`, `L2_ORDER`, `_end`, `KERNEL_OFFSET`, and `FDT_FIXED_BASE` to compute which page-table entries must be adjusted.
- The code reads and writes TTBR0/TTBR1 with `mrrc`/`mcrr` and updates page-table entries with `ldrd`/`strd`.

## Control Flow
- The routine saves callee registers, reads SCTLR, disables the MMU/cache bit path, and issues `dsb`/`isb`.
- It then walks level-2 entries covering the kernel image, updates boot-data entries, adjusts four level-1 entries, and finally updates TTBR0 and TTBR1 by the supplied physical delta in `r0:r1`.
- After table and TTBR updates it invalidates instruction cache and all local TLBs, reenables the MMU using the saved control register, restores registers, and returns.

## Dependencies
- Depends on LPAE page-table layout constants from `<linux/pgtable.h>`, ARM CP15 definitions from `<asm/cp15.h>`, and offsets from `<asm/asm-offsets.h>`.
- Assumes execution from `.idmap.text` with an identity mapping and valid arguments describing the relocation delta and page-table base.

## Integration Points
- Used by early ARM boot/physical-virt remapping code for specific platforms that need to move the physical address space while preserving execution.
- Tightly coupled to LPAE translation-table layout and TTBR programming conventions.

## Risks
- This is extremely early, MMU-sensitive code: ordering, addressing, or range miscalculation errors can hard-lock the machine.
- The routine rewrites both tables and TTBRs in place, so partial failure is catastrophic.
- It is platform-specific enough that changes may go untested on common systems.

## Test/Build Signals
- Primary build signal is successful assembly in LPAE ARM builds.
- Runtime validation requires successful remap boot paths on affected platforms; otherwise failures appear as immediate boot hangs or translation faults.
- No file-local tests exist.

