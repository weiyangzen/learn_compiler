# Research: sources/linux/arch/mips/power/cpu.c

## Purpose
This file contains the MIPS architecture helpers that save and restore processor execution state around suspend/hibernate and identify PFNs that must not be saved.

## Important APIs/data structures
- `saved_status`: cached CP0 status register value.
- `struct pt_regs saved_regs`: register save area shared with assembly resume code.
- `save_processor_state()` / `restore_processor_state()`: architecture suspend/resume hooks.
- `pfn_is_nosave()`: identifies memory reserved for no-save sections.

## Control flow
On suspend, `save_processor_state()` captures CP0 status and conditionally saves the current task’s FPU state if it owns the FPU, then always saves DSP state. On resume, `restore_processor_state()` writes back CP0 status and restores FPU/DSP state under the same ownership assumptions. `pfn_is_nosave()` computes the PFN range spanning `__nosave_begin` to `__nosave_end` and returns whether a PFN falls inside it.

## Dependencies
- MIPS FPU and DSP save/restore helpers.
- Linker-provided section markers for the no-save range.
- Linux suspend framework calling these architecture hooks.

## Integration points
- Paired with `hibernate_asm.S`, which fills and consumes `saved_regs`.
- Used by the generic suspend/hibernate core on MIPS.

## Risks
- FPU restore depends on `is_fpu_owner()` state at both save and restore time; mismatches could drop state.
- Only status/FPU/DSP are managed here; correctness depends on the assembly path preserving the rest of the register context.

## Test/build signals
- Successful suspend/hibernate cycles with intact floating-point and DSP workloads validate these helpers.
- The no-save PFN range should exclude the hibernation staging structures used during resume.
