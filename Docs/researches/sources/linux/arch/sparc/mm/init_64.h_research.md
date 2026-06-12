# Research: sources/linux/arch/sparc/mm/init_64.h

## Purpose
Declares SPARC64 MM initialization symbols that must be shared across C and assembly, especially TLB-miss handling and SMP boot code.

## Important APIs/Data Structures
- Macro `MAX_PHYS_ADDRESS`.
- Externs: `kern_linear_pte_xor`, `sparc64_highest_unlocked_tlb_ent`, `sparc64_kern_pri_context`, `sparc64_kern_pri_nuc_bits`, `sparc64_kern_sec_context`, `kern_locked_tte_data`, `prom_trans`, `prom_trans_ents`.
- Function declarations: `mmu_info`, `prom_world`.
- Structure `linux_prom_translation` containing `virt`, `size`, and `data`.

## Control Flow
- No runtime logic; this file only publishes declarations and shared layout.

## Dependencies
- Includes `<asm/page.h>`.
- Assumes the corresponding definitions live in `init_64.c` and that assembly code can consume the declared symbol layouts correctly.

## Integration Points
- Used by SPARC64 MM code and assembly TLB-miss handlers that need kernel linear mapping metadata or firmware translation records.
- Bridges C-defined boot state into low-level assembly consumers.

## Risks
- Any mismatch between the declared structure/symbol intent here and the real definitions in `init_64.c` would be hard to diagnose, especially from assembly paths.
- Header comments note that some symbols are intentionally non-static solely for low-level access, which increases coupling.

## Test/Build Signals
- Build success across both C and assembly users is the main signal.
- The presence of OBP translation and locked-TTE declarations indicates this header matters during very early and low-level fault/miss handling, not just ordinary C compilation.
