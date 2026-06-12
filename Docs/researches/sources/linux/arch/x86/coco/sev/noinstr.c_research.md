# Research: sources/linux/arch/x86/coco/sev/noinstr.c

## Purpose
This file contains the `noinstr` SEV-ES code that must run without instrumentation in fragile exception/NMI contexts. It manages the #VC IST stack during nested NMI scenarios, sends the NMI-complete VMGEXIT, and implements the low-level per-CPU GHCB borrowing/backup logic.

## Important APIs/Data Structures
- Stack helpers: `on_vc_stack()`, `__sev_es_ist_enter()`, `__sev_es_ist_exit()`.
- NMI completion: `__sev_es_nmi_complete()`.
- GHCB ownership: `__sev_get_ghcb()` and `__sev_put_ghcb()`.
- Depends on `struct sev_es_runtime_data` from `internal.h`, especially `ghcb_active`, `backup_ghcb_active`, and `backup_ghcb`.

## Control Flow
If an NMI interrupts the #VC entry path, `__sev_es_ist_enter()` rewrites the VC IST pointer below the interrupted stack frame and stashes the previous IST value for later restoration. `__sev_es_nmi_complete()` acquires a GHCB, populates an `SVM_VMGEXIT_NMI_COMPLETE` request, executes `VMGEXIT`, and releases the GHCB. GHCB acquisition checks whether the per-CPU GHCB is already active; if so it snapshots the live GHCB into `backup_ghcb` so nested #VC handling does not overwrite state. A second level of nesting beyond that is treated as unrecoverable and panics.

## Dependencies
- TSS/IST accessors from `asm/cpu_entry_area.h`.
- MSR/GHCB definitions from `asm/sev.h` and `internal.h`.
- Per-CPU runtime data set up earlier by `core.c`.

## Integration Points
- Used by NMI and #VC entry/exit code paths rather than ordinary driver logic.
- The GHCB acquisition contract is consumed by `core.c`, `svsm.c`, and `vc-handle.c`.
- The NMI-complete exit informs the hypervisor that nested NMI processing finished safely.

## Risks
- This is reentrancy-critical code: wrong IST adjustment or GHCB state tracking can corrupt exception stacks or lose hypervisor communication state.
- Because it is `noinstr`, debugging options are limited and failures tend to be catastrophic.
- The panic path deliberately clears GHCB-active flags so later emergency logging still works; that recovery behavior is easy to break.

## Test/Build Signals
- Built into the x86 SEV guest path and validated mainly by successful nested #VC/NMI handling at runtime.
- Warnings (`WARN_ON`) and the explicit panic message for double-busy GHCBs are the main failure signals.
