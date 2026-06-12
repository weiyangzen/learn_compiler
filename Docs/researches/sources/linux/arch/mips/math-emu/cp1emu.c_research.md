# Research: sources/linux/arch/mips/math-emu/cp1emu.c

## Purpose
- Implements the high-level MIPS COP1 instruction emulator, including instruction decoding, microMIPS translation, branch-delay handling, IEEE754 operation dispatch, and the main emulation loop.

## Important APIs/Data Structures
- `microMIPS32_to_MIPS32()` rewrites many compressed floating-point opcodes into a common MIPS32 form.
- `isBranchInstr()` and `cop1Emulate()` decode control flow, data moves, comparisons, conversions, and arithmetic against `struct pt_regs`, `struct mips_fpu_struct`, and the IEEE754 helper layer.
- `fpu_emulator_cop1Handler()` is the external entry point that fetches instructions, preserves or initializes FPU context, iterates until a non-FPU instruction or signal, and returns POSIX-style fault codes such as `SIGILL`, `SIGBUS`, or `SIGFPE`.

## Control Flow
- The handler fetches either regular MIPS or microMIPS instruction pairs, optionally skips NOPs, translates compressed encodings, dispatches to operation-specific emulation paths, updates FCSR exception bits, writes results back to FPRs or control bits, and advances EPC until hardware takeover or an ISA-mode change requires exit.

## Dependencies
- Depends on low-level instruction-format definitions, branch helpers, FPU save/restore state, userspace memory access helpers, performance/debug statistics, and the IEEE754 single/double software arithmetic library.

## Integration Points
- This is the glue between kernel exception handling and the math-emulation library files such as `dp_add.c`, `dp_mul.c`, `dp_cmp.c`, and their single-precision counterparts.

## Risks
- It is one of the most delicate files in the MIPS port because it combines ISA decoding, lazy FPU ownership, exception semantics, and userspace-visible IEEE behavior; small decoding errors become silent numerical corruption or wrong signals.

## Test/Build Signals
- Validation requires FPU-emulation test coverage across arithmetic, conversions, comparisons, branch-delay cases, microMIPS encodings, and correct signal delivery for invalid operations or memory faults.
