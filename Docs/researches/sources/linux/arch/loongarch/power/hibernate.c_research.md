# Research: sources/linux/arch/loongarch/power/hibernate.c

## Purpose
This file handles LoongArch hibernation CPU-state save/restore and bridges the generic swsusp flow to LoongArch assembly suspend/resume routines.

## Important APIs/data structures
- `save_processor_state()` and `restore_processor_state()`.
- `pfn_is_nosave(unsigned long pfn)`.
- `swsusp_arch_suspend()` and `swsusp_arch_resume()`.
- Saved state: `saved_crmd`, `saved_prmd`, `saved_euen`, `saved_ecfg`, `saved_pcpu_base`, and global `saved_regs`.

## Control flow
- `save_processor_state()` saves counters, key control CSRs, per-CPU base, and FPU state if the current task owns the FPU.
- `restore_processor_state()` reverses that process after resume and syncs time counters.
- `pfn_is_nosave()` excludes the `__nosave` linker section from suspend image capture.
- `swsusp_arch_suspend()` enables PCI wake support and jumps into `swsusp_asm_suspend()`.
- `swsusp_arch_resume()` flushes the entire TLB to avoid resume-time mismatches, then enters `swsusp_asm_resume()`.

## Dependencies
- LoongArch CSR, FPU, time-counter, and TLB flush helpers.
- Generic suspend framework.
- Linker symbols `__nosave_begin` and `__nosave_end`.

## Integration points
- Invoked by the generic software suspend/hibernate framework.
- Depends on assembly routines in `hibernate_asm.S` to preserve GPRs and restore memory image contents.

## Risks
- Incomplete CSR or coprocessor state capture would cause subtle post-resume corruption.
- TLB flush before resume is mandatory here; removing it would risk stale translations during image restore.
- The nosave range depends on linker-section correctness.

## Test/build signals
- Runtime signals: successful suspend-to-disk and resume, restored FPU state, and absence of post-resume TLB-related crashes.
