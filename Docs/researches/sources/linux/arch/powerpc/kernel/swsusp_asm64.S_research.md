# Research: sources/linux/arch/powerpc/kernel/swsusp_asm64.S

## Purpose
Implements the main 64-bit PowerPC hibernation assembly backend, covering CPU state save, restored-image copyback, cache/TLB cleanup, and final CPU state reconstruction.

## Important APIs/data structures
- `swsusp_save_area`: fixed save block for SP, LR, CR, MSR, XER, TB, r2, r12-r31, and platform-specific SDR1/TCR/SPRG1 fields.
- `swsusp_arch_suspend`: saves machine state and calls `swsusp_save`.
- `swsusp_arch_resume`: resumes from `restore_pblist`.
- Macros:
  `SAVE_SPR`, `RESTORE_SPR`, `SAVE_SPECIAL`, `RESTORE_SPECIAL`, `SAVE_REGISTER`, `RESTORE_REGISTER`.

## Control flow
- Suspend path saves control registers, stable TB, nonvolatile GPRs, MSR/XER, and either SDR1 or TCR/SPRG1 depending on platform, then creates temporary stack space and calls `swsusp_save`.
- Resume path stops Altivec streams, copies every page in `restore_pblist` back to its original address, flushes caches and invalidates TLBs on Book3S64, restores TB and nonvolatile registers, then restores MSR and platform-specific timer/MMU state.
- Before exiting it calls `slb_flush_and_restore_bolted` on Book3S64 and `do_after_copyback()` for higher-level PPC64 post-resume repair, then restores LR and returns success.

## Dependencies
- Generic suspend metadata: `restore_pblist`, `swsusp_save`, `do_after_copyback`.
- PPC64 CPU feature fixups, Book3S64 MMU helpers, and optional timer/TLB handling for non-Book3S paths.

## Integration points
- Core low-level resume backend for PPC64 hibernation.
- Connects to `swsusp_64.c` through `do_after_copyback()` and to Book3S64 SLB maintenance code.

## Risks
- Early resume runs in a fragile environment where caches, TLBs, and translation state are being rebuilt while code is still executing.
- Platform split between Book3S64 and non-Book3S changes which saved state is authoritative.
- The page copyback loop assumes `restore_pblist` and original physical memory layout are correct.

## Test/build signals
- Build signals:
  feature branching for `CONFIG_PPC_BOOK3S_64` and CPU Altivec support.
- Useful validation:
  PPC64 hibernate/resume, SLB restoration on Book3S64, and post-resume device/IOMMU behavior.
