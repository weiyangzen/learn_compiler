# Research: sources/linux/arch/sh/kernel/cpu/sh4/fpu.c

## Purpose
This file handles SH-4 hardware FPU context management and software assist for exceptional floating-point cases, especially denormal handling and IEEE trap emulation.

## Important APIs/data structures
- `save_fpu()` and `restore_fpu()`: save/restore the hardware FPU state in each task's `thread.xstate->hardfpu` area.
- `denormal_to_double()`: normalizes paired single-precision registers into a double-precision representation.
- `ieee_fpe_handler()`: decodes faulting FPU instructions and emulates several denormal arithmetic cases.
- `float_raise()` and `float_rounding_mode()`: hooks used by `softfloat.c`.
- `BUILD_TRAP_HANDLER(fpu_error)`: creates the architecture trap entry for FPU errors.

## Control flow
- Normal context switching uses `save_fpu()` and `restore_fpu()` to transfer register state between hardware and task storage.
- On an FPU exception, `fpu_error` reaches `ieee_fpe_handler()`, which decodes instruction nibbles from the faulting opcode and chooses an emulation path.
- The handler restores the current task's FPU state, invokes softfloat helper operations for supported denormal cases, updates FPSCR flags, and either resumes execution or reports failure.
- `float_raise()` records exception flags for the softfloat layer, and `float_rounding_mode()` exposes FPSCR rounding state.

## Dependencies
- SH task/thread structures and hard-FPU save area definitions.
- External arithmetic helpers like `float32_add`, `float32_sub`, `float32_mul`, `float32_div`, and `float64_to_float32` from `softfloat.c`.
- Trap and signal-handling infrastructure that routes FPU exceptions here.

## Integration points
- Context-switch code and signal handling depend on the save/restore functions.
- `softfloat.c` calls back into `float_raise()` and `float_rounding_mode()`.
- Trap setup associates hardware FPU faults with the generated `fpu_error` handler.

## Risks
- The instruction decoder covers selected patterns only; unsupported encodings fall back out, so edge cases depend on exact opcode knowledge.
- FPU state corruption is a system-wide risk because the code manipulates per-task register images directly.
- Denormal emulation bugs can silently change numerical results rather than crashing.

## Test/build signals
- Build signal is correct linkage with SH FPU support and softfloat helpers.
- Runtime validation requires context-switch, signal, and exceptional floating-point tests on SH-4 hardware.
- Regressions may appear as numerical mismatches, repeated FPU traps, or task-to-task state leakage.

