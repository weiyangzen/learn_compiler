# Research: sources/linux/arch/powerpc/kernel/swsusp_85xx.S

## Purpose
Implements the BookE/e500 85xx hibernation save and resume assembly, tailored to that CPU family’s SPR set and cache/TLB maintenance model.

## Important APIs/data structures
- `swsusp_save_area`: stores SP, LR, CR, MSR, TCR, SPRG0-7, TB, r2, and r12-r31.
- `swsusp_arch_suspend`: snapshot entry that saves CPU state and calls `swsusp_save`.
- `swsusp_arch_resume`: copyback and state restore path.

## Control flow
- Suspend path saves general control state, stable timebase values from TBRU/TBRL, all SPRGs, and nonvolatile GPRs, then invokes `swsusp_save`.
- Resume path walks `restore_pblist`, copies saved pages back, flushes L1 dcache and instruction cache through external helpers, invalidates TLBs, restores SPRGs and MSR, then rebuilds timebase/TCR/TSR/decrementer state.
- The epilogue restores CR, r2, r12-r31, SP, LR, returns `0`, and resumes the restored kernel image.

## Dependencies
- e500/BookE timer and SPR definitions.
- External cache/TLB helpers: `flush_dcache_L1`, `flush_instruction_cache`, `_tlbil_all`.
- Generic hibernation `swsusp_save` and page-backup metadata.

## Integration points
- Architecture backend for hibernation on 85xx/e500 style systems, parallel to the 32-bit and 64-bit variants.

## Risks
- Uses a simple physical copyback loop and assumes the resume environment can safely access all required memory directly.
- SPR restore order is important because MSR, TB, TCR, and TSR interact with timer exceptions immediately after restore.

## Test/build signals
- Build signals:
  targeted at the BookE/e500 environment, no generic fallback inside the file.
- Useful validation:
  hibernate/resume on 85xx boards, timer correctness after resume, and cache/TLB coherency checks.
