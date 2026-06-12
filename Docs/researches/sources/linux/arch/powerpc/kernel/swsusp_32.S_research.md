# Research: sources/linux/arch/powerpc/kernel/swsusp_32.S

## Purpose
Implements 32-bit PowerPC hibernation save and resume assembly, including CPU register snapshotting, page copyback, MMU re-enable, and timebase restoration.

## Important APIs/data structures
- Global `swsusp_save_area`: fixed save block containing SP, LR, CR, MSR, SDR1, SPRGs, BATs, timebase, and nonvolatile GPRs.
- `swsusp_arch_suspend`: saves CPU state and calls `swsusp_save`.
- `swsusp_arch_resume`: restores the hibernated image and CPU state.
- Local helper `turn_on_mmu`: uses SRR0/SRR1 plus `rfi` to restore the saved MSR.

## Control flow
- Suspend path stores LR/CR/SP/r2/r12-r31, MSR, SDR1, stable TB, SPRGs, and BAT mappings into `swsusp_save_area`, then calls into generic `swsusp_save`.
- Resume path disables data translation, walks `restore_pblist`, copies each saved page back to its original location, performs simple cache invalidate/flush loops, then restores MMU-related state from the save area.
- After TLB invalidation, it restores MSR through `turn_on_mmu`, restores TB and decrementer, reloads CR/nonvolatile GPRs/SP/LR, and returns with `r3 = 0`.

## Dependencies
- Hibernation metadata such as `restore_pblist` and `struct pbe` offsets.
- PowerPC 32-bit MMU/BAT/TLB instructions and feature fixups.
- Generic `swsusp_save`.

## Integration points
- Entered from the generic hibernation path as the architecture backend for 32-bit systems.
- Relies on the resumed kernel image matching the loader image closely enough for the early restore code and fixed save area to remain valid.

## Risks
- Resume runs with translation partly disabled and uses hand-written copy/cache/TLB loops; any mapping mismatch is fatal.
- Comments explicitly note limitations for some CPUs and that the code assumes the loader and resumed kernels are effectively identical.
- BAT restore blocks are currently compiled out, which makes correctness depend on other mapping assumptions.

## Test/build signals
- Build signals:
  uses MMU feature fixups and optional Altivec stream stop handling.
- Useful validation:
  32-bit hibernate/resume, page copyback integrity, TB continuity after resume, and resume behavior on CPUs with different BAT/MMU characteristics.
