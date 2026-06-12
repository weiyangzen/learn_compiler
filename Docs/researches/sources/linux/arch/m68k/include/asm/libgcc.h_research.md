# Research: sources/linux/arch/m68k/include/asm/libgcc.h

## Purpose
Provides an architecture-optimized 64-bit multiply helper macro for m68k CPUs that support the necessary long multiply instruction.

## Important APIs/Data Structures
- Defines `umul_ppmm(w1, w0, u, v)` unless `CONFIG_CPU_HAS_NO_MULDIV64` is set.
- The macro emits `mulu.l` and returns high and low 32-bit halves through output operands.

## Control Flow
- Pure macro expansion: toolchain and config selection decide whether callers get the inline-asm helper or fall back to the generic C implementation in libgcc support code.

## Dependencies
- Intended for `lib/muldi3.c` and depends on assembler support for the operand form used by `mulu.l`.

## Integration Points
- Hooks into generic compiler-runtime emulation paths so kernel 64-bit multiplication on 32-bit m68k can be efficient.

## Risks
- Operand constraints are architecture- and compiler-sensitive.
- If enabled for unsupported CPUs, generated code would fail to assemble or trap at runtime.

## Test/Build Signals
- Build signal is successful assembly of `umul_ppmm` call sites when the config says hardware support exists.
- Runtime validation should compare 64-bit multiply results against software fallbacks on representative CPUs.
