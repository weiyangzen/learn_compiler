# Research: sources/linux/arch/mips/kernel/octeon_switch.S

## Purpose
This assembly file implements Octeon-specific context-switch helpers beyond the generic MIPS register save/restore path. It provides the `resume` task switch routine, COP2 crypto/DFA state save and restore helpers, and multiplier-state save/restore routines for Octeon II/III hardware.

## Important APIs/Data Structures
- `resume` is the scheduler-facing task switch primitive.
- `octeon_cop2_save` and `octeon_cop2_restore` move the Octeon COP2 CRC, LLM, crypto, hash, GFM, and SHA3 state to and from `struct octeon_cop2_state`.
- `octeon_mult_save*` and `octeon_mult_restore*` preserve Octeon multiplier pipeline state in the current `pt_regs`.
- The file uses many structure offsets from `asm-offsets.h` such as `THREAD_*`, `OCTEON_CP2_*`, and `PT_MTP/PT_MPL`.

## Control Flow
- `resume` saves the outgoing thread's status and nonscratch registers, optionally snapshots user-visible CVMSEG, restores the incoming thread's state, rebuilds the saved kernel stack pointer, restores status bits, and returns with the previous task pointer in `v0`.
- COP2 save/restore paths branch based on `CvmCtl` feature-disable bits and processor revision so pass-1, later Octeon, and Octeon III state layouts are handled correctly.
- Multiplier save/restore routines come in generic padded-entry wrappers plus Octeon II and Octeon III implementations that read or write the hardware multiplier registers in architecture-specific order.

## Dependencies
- Depends on scheduler/thread structure layout generated into `<asm/asm-offsets.h>`.
- Assumes Octeon-specific CP0 and COP2 register semantics and instructions are available.

## Integration Points
- `resume` is part of the scheduler's low-level context-switch path on Octeon-based kernels.
- COP2 and multiplier helpers are consumed by exception-entry or task-switch code that must preserve Octeon-specific execution state.

## Risks
- Context-switch assembly is among the highest-risk architecture code because mistakes corrupt task state globally.
- COP2 state layout varies by feature bits and processor generation; mismatches would cause silent cryptographic or accelerator corruption.

## Test/Build Signals
- Runtime validation includes stable task switching, preservation of CVMSEG/user state, correct COP2 accelerator behavior across context switches, and correct multiplier state across exceptions on Octeon II/III systems.
- The presence of variant-specific helper symbols suggests board/CPU-specific runtime patching or selection elsewhere should also be exercised.
