# Research: sources/linux/arch/m68k/include/asm/fpu.h

## Purpose
Defines the maximum saved FPU state size for each m68k CPU/FPU configuration so thread state and context-switch code can size floating-point save areas correctly.

## Important APIs/Data Structures
- The only exported contract is `FPSTATESIZE`, with values selected for 68020/030, 68040, 68060, MMU-enabled ColdFire, FPU emulation, or no-FPU cases.

## Control Flow
- Pure preprocessor selection: compile-time `CONFIG_*` guards choose one numeric constant and there is no runtime logic.

## Dependencies
- Depends entirely on architecture configuration symbols such as `CONFIG_M68040`, `CONFIG_M68KFPU_EMU`, and `CONFIG_COLDFIRE`.

## Integration Points
- Included by low-level task/thread, signal, and exception code that allocates or copies FPU save buffers.
- Must stay consistent with any assembler-visible layout assumptions in math-emulation or context-switch paths.

## Risks
- A mismatched `FPSTATESIZE` would corrupt saved register state or overrun task storage.
- The ColdFire branch is conditional on both `CONFIG_COLDFIRE` and `CONFIG_MMU`, so configuration drift can change layout unexpectedly.

## Test/Build Signals
- Build-time signal is successful compilation of thread/FPU save code for each selected CPU family.
- Runtime signal is stable FPU context switching across fork, signal delivery, and preemption on supported CPUs.
