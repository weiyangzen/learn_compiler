# Research: sources/linux/arch/powerpc/kvm/book3s_segment.S

## Purpose
This file contains the shared real-mode guest entry and exit trampoline used by Book3S PR KVM after low-memory handoff. It switches between host and guest segment/MMU contexts, preserves the minimal host state needed for exception handling, snapshots guest register/SPR state on exit, and prepares the return into the high-memory C/assembly exit handler.

## Important APIs/Data Structures
- Entry/exit symbols:
  - `kvmppc_handler_trampoline_enter`
  - `kvmppc_interrupt_pr`
  - `kvmppc_handler_trampoline_exit`
- Included sub-architecture helpers:
  - `book3s_64_slb.S` on 64-bit
  - `book3s_32_sr.S` on 32-bit
- Key state fields:
  - `HSTATE_*` fields for host scratch/MSR/handler state
  - `SVCPU_*` fields for guest register state
- Special handling:
  - guest-mode flag `HSTATE_IN_GUEST`
  - optional dcbz32 via `HID5`
  - optional `FSCR` save/restore
  - last-instruction fetch path

## Control Flow
- Entry path (`kvmppc_handler_trampoline_enter`):
  - receives host/guest MSR state and the high-memory return handler address,
  - stores host LR/MSR/R1/R2 into `HSTATE_*`,
  - marks guest mode active,
  - loads guest segment state via `LOAD_GUEST_SEGMENTS`,
  - optionally swaps guest `FSCR` and enables dcbz32 behavior,
  - restores guest CTR/LR/CR/XER and GPRs,
  - loads guest PC/MSR into SRR0/SRR1 and `rfi`s into the guest.
- Exit path (`kvmppc_interrupt_pr` / `kvmppc_handler_trampoline_exit`):
  - saves volatile guest GPRs immediately,
  - restores host R1/R2 so faults can be handled on the host stack,
  - snapshots guest PC/MSR into shadow state,
  - saves guest CR/XER/DAR/DSISR/CTR/LR and fault metadata,
  - for selected exits, temporarily enables DR and fetches the faulting guest instruction into `SVCPU_LAST_INST`,
  - clears guest mode and reloads host segment state,
  - restores host `FSCR`/HID5 state as needed,
  - sets SRR0/SRR1 (or HSRR0/HSRR1) to the high-memory handler and optionally routes through real Linux interrupt handlers for external/decrementer/perfmon/doorbell interrupts before returning.

## Dependencies
- Depends on the 32-bit or 64-bit segment helper include files for actual segment/SLB manipulation.
- Uses feature-fixup sections for HVMODE and ARCH_207S capability-specific behavior.
- Relies on `HSTATE_*` and `SVCPU_*` layout definitions from the KVM assembly headers.
- Closely coupled to `book3s_rmhandlers.S` on entry and `book3s_interrupts.S` on final high-memory exit processing.

## Integration Points
- This is the shared core of PR guest entry/exit once low-memory code has determined an exception belongs to KVM.
- The fetched `SVCPU_LAST_INST` value is consumed later by the C exit path for instruction emulation and paired-single handling.
- The guest-mode flag is used by low-memory exception trampolines to distinguish guest exceptions from host exceptions.

## Risks
- The quick last-instruction fetch path temporarily changes guest-mode semantics and assumes 4-byte instruction width; the file explicitly disables prefixed instructions for PR KVM.
- TM handling is delicate: the exit path manually preserves `MSR[TS]` bits rather than relying on `rfi`, because transactional state changes at the wrong point can raise further exceptions.
- Guest execution depends on exact save/restore ordering of CR/XER/LR/CTR and segment state; subtle mistakes here would be extremely difficult to debug.
- HID5/FSCR save-restore behavior is CPU-feature-sensitive and easy to regress on new processors.

## Test/Build Signals
- Build-time success depends on the selected 32-bit or 64-bit segment helper file and the feature-fixup macros assembling correctly.
- Runtime validation comes from stable guest entry/exit, correct capture of last-faulting instruction for emulation, and correct handling of guest exceptions that must first run through host interrupt handlers.
- Regressions usually appear as impossible guest exceptions, corrupted guest SPR/GPR state, or failure to re-enter the high-memory handler cleanly.
