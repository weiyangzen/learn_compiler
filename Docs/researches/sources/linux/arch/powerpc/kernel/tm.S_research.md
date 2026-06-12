# Research: sources/linux/arch/powerpc/kernel/tm.S

## Purpose
Provides low-level transactional memory support routines for PowerPC, covering TM enable/disable, TM SPR save/restore, transaction abort, reclaim of checkpointed state on context switch or signal delivery, and recheckpointing on resume.

## Important APIs/data structures
- Exported entry points:
  `tm_enable`, `tm_disable`, `tm_save_sprs`, `tm_restore_sprs`, `tm_abort`, `tm_reclaim`, `__tm_recheckpoint`.
- Uses `thread_struct` TM fields:
  checkpointed GPRs (`PT_CKPT_REGS`), checkpointed FP/VR state, TM SPRs (`TFHAR`, `TEXASR`, `TFIAR`), PPR, DSCR, TAR, AMR.
- Local TM frame slots:
  `TM_FRAME_L0`, `TM_FRAME_L1`.

## Control flow
- `tm_enable`/`tm_disable` simply toggle the MSR TM bit so privileged code can access TM SPRs.
- `tm_save_sprs` and `tm_restore_sprs` move the architected TM SPR trio between hardware and the thread structure.
- `tm_abort` issues `TABORT` with the caller-supplied cause.
- `tm_reclaim` is the heavy path:
  it saves kernel state, enables FP/VMX/VSX in MSR, verifies suspended transaction state, uses `TRECLAIM`, switches back from checkpointed user GPRs to kernel PACA/stack state, saves checkpointed user GPR/FPR/VR/VSR state into the thread structure, stores TM metadata, restores kernel AMR/MSR, and exits with CPU DSCR reset to the kernel default.
- `__tm_recheckpoint` performs the inverse:
  reloads checkpointed FP/VR/VSR and GPR/control state from the thread structure, restores TAR/AMR/PPR/DSCR, performs sanity checks on TEXASR and MSR, temporarily turns off RI, restores user r1/r13, and commits the checkpointed state with `TRECHKPT`.

## Dependencies
- PowerPC TM instructions and SPR definitions.
- Generated asm offsets for `thread_struct`, pt_regs, PACA, FP/VR state layouts.
- Optional VSX/Altivec helpers through assembly macros and feature fixups.

## Integration points
- Consumed by signal handling, context switch code, and TM exception/recovery paths.
- Complements the C-level signal/TM logic in `signal_64.c`, which expects checkpointed and transactional thread state to live in the layouts this file reads and writes.

## Risks
- Extremely fragile assembly with deliberate periods where MSR_RI is cleared and only bolted stack/PACA accesses are safe.
- Any mismatch between saved thread layout and restore logic corrupts transactional or checkpointed user state.
- Sanity traps (`tdeqi`, `tdnei`) intentionally crash on impossible TM state rather than attempting recovery.

## Test/build signals
- Build signals:
  feature branching for `CONFIG_VSX` and Altivec/VSX CPU support.
- Useful validation:
  TM context switches, TM-aware signal delivery/return, explicit transaction abort paths, and kernel selftests that exercise suspended/active TM transitions.
