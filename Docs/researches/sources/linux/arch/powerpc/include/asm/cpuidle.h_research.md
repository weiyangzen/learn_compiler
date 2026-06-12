# Research: sources/linux/arch/powerpc/include/asm/cpuidle.h

## Purpose
Describes PowerNV idle-state bookkeeping and PSSCR validation helpers for deep stop states on POWER systems.

## Important APIs/data structures
It defines thread/core idle-state encodings such as `PNV_THREAD_*`, bit layout constants for packed core state, PSSCR default masks and extractors, `struct pnv_idle_states_t`, exported state arrays `pnv_idle_states`/`nr_pnv_idle_states`, `pnv_cpu_offline()`, `validate_psscr_val_mask()`, and `report_invalid_psscr_val()`.

## Control flow
Firmware- or platform-discovered idle states populate `pnv_idle_states`. Validation code checks PSSCR encodings before states are exposed, and the inline reporter maps specific validation failures to warnings about EC/ESL mismatches.

## Dependencies
Guarded by `CONFIG_PPC_POWERNV`; non-assembler declarations also rely on printk helpers from surrounding kernel headers in includers.

## Integration points
Used by PowerNV cpuidle and low-level idle assembly (`idle_book3s.S` is referenced in comments) to coordinate thread/core stop state transitions.

## Risks
Packed bitfield conventions are tightly coupled to firmware and assembly code. Invalid PSSCR values can produce wrong wakeup vectors or broken deep-stop handling, and the header explicitly documents backward-compatibility behavior for older firmware.

## Test/build signals
Build signals are PowerNV cpuidle compilation. Runtime confidence comes from entering/exiting nap/sleep/winkle states and from warning logs when malformed PSSCR state descriptions are encountered.
