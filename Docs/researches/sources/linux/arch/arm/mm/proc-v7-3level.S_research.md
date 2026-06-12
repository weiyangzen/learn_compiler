# Research: sources/linux/arch/arm/mm/proc-v7-3level.S

## Purpose
Defines the generic ARMv7 LPAE/3-level MMU helpers for TTBR switching, 64-bit PTE programming, and boot-time TTBR/TTBCR setup.

## Important APIs/Data Structures
- `cpu_v7_switch_mm` and `cpu_v7_set_pte_ext` for LPAE.
- Endianness-sensitive register aliases `rpgdl/rpgdh` and `rl/rh`.
- TTBR/attribute constants for LPAE, plus `PRRR`/`NMRR` used as MAIR values.
- Macro `v7_ttb_setup` and control template `v7_crval`.

## Control Flow
- `cpu_v7_switch_mm()` extracts the ASID from `mm->context.id`, folds it into the upper TTBR bits, writes TTBR0 with `mcrr`, and issues an ISB.
- `cpu_v7_set_pte_ext()` validates the Linux PTE, clears validity for `L_PTE_NONE`, derives `PTE_AP2` from the dirty/readonly state, and stores the 64-bit hardware PTE with `strd`.
- `v7_ttb_setup` decides whether split TTBRs are safe based on `PHYS_OFFSET <= PAGE_OFFSET`, programs TTBCR, and loads TTBR1 accordingly.

## Dependencies
- ARM LPAE page-table bit definitions and shared helper macros from `<asm/assembler.h>` and `proc-macros.S`.
- Build-time endianness affects register pairing and must stay consistent with the ABI.

## Integration Points
- Used by ARMv7 LPAE processor support and must match the page-table layout produced by the C-side ARM LPAE MM code.
- The TTBR split decision integrates with secondary CPU boot because the comments explicitly guard against TTBR1 identity-map misuse.

## Risks
- 64-bit PTE programming is highly layout-sensitive; endianness or bit-position mistakes would break all LPAE mappings.
- The TTBR split heuristic is subtle and tied to boot-time physical/virtual layout assumptions.

## Test/Build Signals
- Activated under ARM LPAE builds and validated by successful boot, correct permission handling, and stable secondary CPU bring-up.
- No direct selftests live here; integration testing is architecture boot and MMU correctness.
