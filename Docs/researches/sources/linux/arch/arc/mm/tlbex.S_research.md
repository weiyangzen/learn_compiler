# Research: sources/linux/arch/arc/mm/tlbex.S

## Purpose
Implements ARC assembly fast paths for I-TLB and D-TLB miss exceptions, including page-table walking, permission checks, PTE update, TLB descriptor construction, and slow-path handoff to `do_page_fault()`.

## Important APIs/Data Structures
- Entry points are `EV_TLBMissI` and `EV_TLBMissD`.
- Macros `TLBMISS_FREEUP_REGS`, `TLBMISS_RESTORE_REGS`, `LOAD_FAULT_PTE`, `CONV_PTE_TO_TLB`, and `COMMIT_ENTRY_TO_MMU` structure the handler.
- `ex_saved_reg1` provides temporary scratch storage on ARCompact, with SMP-aware per-CPU layout when needed.

## Control Flow
- On entry, a minimal register-save prologue frees enough registers to run without a full stack switch.
- `LOAD_FAULT_PTE` walks the software page tables using the fault address and current PGD.
- Fast paths validate PTE presence and permissions, set accessed/dirty bits, translate the PTE into MMU PD registers, commit the TLB entry, restore scratch regs, and `rtie`.
- Any missing table, invalid permission, or other unsupported case branches to `do_slow_path_pf`, restores scratch state, and falls through to the regular exception path calling `do_page_fault()`.

## Dependencies
- Depends on exact page-table level configuration, PAE/THP options, ARC aux register semantics, and current-PGD scratch state initialized by MMU setup.
- Slow path integrates with C code in `fault.c`.

## Integration Points
- This is the first-line refill path for TLB misses before the generic page-fault code runs.
- Its PTE updates must remain consistent with the software TLB creation logic in `tlb.c`.

## Risks
- The code is highly sensitive to MMU version, SMP mode, and stack/register conventions.
- Fast-path permission logic duplicates part of the C fault logic; divergence would create hard-to-debug inconsistencies.
- THP and PAE handling increase complexity in the page-table walk and PD construction macros.

## Test/Build Signals
- Runtime signals are low-latency successful TLB refills, correct fallback to `do_page_fault()`, and no corruption in nested or SMP TLB miss cases.
- Build/config signals derive from successful assembly across ARCompact/ARCv2, SMP, PAE, and THP combinations.
