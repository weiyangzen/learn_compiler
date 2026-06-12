# Research: sources/linux/arch/sparc/kernel/winfixup.S

## Purpose
This file handles SPARC64 register-window spill/fill fixups when the user stack pointer is unusable or when spill/fill processing itself faults.

## Important APIs/Data Structures
- Key labels: `fill_fixup`, `spill_fixup`, `spill_fixup_mna`, `spill_fixup_dax`, `fill_fixup_mna`, and `fill_fixup_dax`.
- Uses thread-info fields for saved windows, fault code, and fault address (`TI_WSAVED`, `TI_REG_WINDOW`, `TI_RWIN_SPTRS`, `TI_FAULT_CODE`, `TI_FAULT_ADDR`).
- Writes `FAULT_CODE_WINFIXUP`-tagged fault metadata for later C handling.

## Control Flow
- `fill_fixup` records fault details, restores the correct `%cwp`, and falls into the normal trap-entry path to call `do_sparc64_fault()`.
- `spill_fixup*` saves the current register window into the thread's software buffer, handling 32-bit and 64-bit tasks separately.
- If the trap came from privileged mode and the save succeeded, it retries directly; otherwise it records a synthetic DTLB write fault and invokes the C fault handler.
- `*_mna` and `*_dax` variants resume at adjusted `%tnpc` values and dispatch to misalignment or data-access exception handlers depending on `tlb_type`.

## Dependencies
- Depends on SPARC64 trap-entry labels, thread-info offsets, fault-code constants, and `traps_64.c` handlers.
- Assumes the assembly spill/fill macros elsewhere no longer rely on nested save/restore through trap entry, as noted in the header comment.

## Integration Points
- Used by trap-table spill/fill fixup vectors in the SPARC64 trap machinery.
- Populates the same software window buffer later drained by `windows.c`.

## Risks
- Saves raw register windows into per-thread memory in trap context; offset mistakes would corrupt task state.
- Retry-vs-fault routing depends on exact `%tstate` privilege checks and `%cwp` restoration.

## Test/Build Signals
- Strongly tied to `TI_*` and `FAULT_CODE_*` constants checked elsewhere by C code.
- Link-time integration with `do_sparc64_fault`, `sun4v_do_mna`, and access-exception handlers provides immediate breakage if interfaces drift.

