# Research: sources/linux/arch/m68k/include/asm/math-emu.h

## Purpose
Defines the software FPU emulation data structures, status/control bit constants, debug hooks, and assembler-access macros used by the m68k math emulator.

## Important APIs/Data Structures
- Publishes FPSR/FPCR bit positions and rounding/precision constants.
- Defines `union fp_mant64`, `union fp_mant128`, `struct fp_ext`, and `struct fp_data`, which model the emulator's internal floating-point register state.
- Exposes `FPDATA` plus optional debug helpers `dprint()` and `uprint()`.
- In assembler mode, defines offsets into task and stack state and helper macros like `fp_get_fp_reg`, `fp_get_pc`, `fp_get_instr_word`, `getuser`, and `putuser`.

## Control Flow
- C-side emulator code accesses `current->thread.fp` through `FPDATA`.
- Assembler decode/execute paths use the provided macros to fetch instructions, manipulate emulated registers, and recover from user-space access faults via fixup sections.

## Dependencies
- Includes `asm/setup.h`, `linux/linkage.h`, `linux/kernel.h`, and `linux/sched.h`.
- Assumes consistency with `asm/fpu.h` sizing and with task/thread offset definitions in assembly.

## Integration Points
- Core contract for the m68k FPU emulation subsystem, bridging C arithmetic helpers and assembly exception/decoder paths.
- Debug output integrates with kernel logging when `FPU_EMU_DEBUG` is enabled.

## Risks
- Structure layout and assembler offsets must remain perfectly synchronized; drift would corrupt emulated FPU state.
- The user-space access macros embed exception-table machinery directly, so small mistakes could break fault recovery in the emulator.

## Test/Build Signals
- Build signal is successful assembly and compilation of math-emulation code with matching offsets and state sizes.
- Runtime validation should include unimplemented-instruction trapping, signal delivery, fault recovery on operand fetches, and numeric correctness across rounding modes.
