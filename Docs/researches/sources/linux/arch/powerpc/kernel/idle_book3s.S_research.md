# Research: sources/linux/arch/powerpc/kernel/idle_book3s.S

## Purpose
This file contains Book3S idle-entry helpers for stop/nap/sleep/winkle-style states, including generic save/restore wrappers for idle states that may lose GPR contents and direct power4/970 nap support.

## Important APIs/data structures
- Stop-state helpers: `isa300_idle_stop_noloss`, `isa300_idle_stop_mayloss`.
- Lost-register return helper: `idle_return_gpr_loss`.
- ISA 2.06 real-mode idle helper: `isa206_idle_insn_mayloss`.
- Power4 path: `power4_idle_nap`, `power4_idle_nap_return`.
- Shared macro: `IDLE_STATE_ENTER_SEQ_NORET`.
- PACA storage field: `PACAR1`.
- Thread-flag dependency: `_TLF_NAPPING`.

## Control flow
- `isa300_idle_stop_noloss` writes `PSSCR`, executes `stop`, and simply returns with `r3=0` if the wakeup preserved state.
- `isa300_idle_stop_mayloss` and `isa206_idle_insn_mayloss` save stack pointer, LR, CR, and non-volatile GPRs into the red zone/PACA before entering stop/nap/sleep/winkle instructions that may destroy GPR state.
- If wakeup loses GPRs, the wakeup interrupt path calls `idle_return_gpr_loss`, which restores the preserved register set and returns directly to the original caller with the wake reason in `r3`.
- `isa206_idle_insn_mayloss` selects between NAP, SLEEP, and WINKLE encodings after executing the architecturally required real-mode enter sequence.
- `power4_idle_nap` sets `_TLF_NAPPING`, enables power mode in MSR, and loops until an interrupt returns through `power4_idle_nap_return`.

## Dependencies
- Offsets from `asm/asm-offsets.h`, cpuidle constants from `asm/cpuidle.h`, and instruction encodings from `asm/ppc-opcode.h`.
- Wakeup exception code elsewhere must know when to call `idle_return_gpr_loss`.

## Integration points
- Used by higher-level platform code that chooses a specific stop/nap/sleep state.
- Shares contracts with wakeup interrupt code for lost-register states and with KVM nap handling through saved `r2`.
- Cooperates with C-side idle policy code such as `power4_idle()` in `idle.c`.

## Risks
- The may-loss entry points depend on exact red-zone layout and wakeup-side conventions; any mismatch corrupts restored state.
- Real-mode entry sequences are architecture-specific and intentionally unforgiving.
- Different idle states have different wakeup guarantees, so callers must choose the matching helper.

## Test/build signals
- Build gates include `CONFIG_PPC_P7_NAP` and `CONFIG_PPC_970_NAP`.
- Runtime validation requires real hardware or firmware support for stop/nap/sleep/winkle states plus wakeup interrupt coverage.
- No direct tests are embedded in the file.
