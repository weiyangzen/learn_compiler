# Research: sources/linux/arch/x86/math-emu/errors.c

## Purpose
Centralizes exception handling, diagnostic dumping, NaN propagation, and overflow/underflow/stack-fault responses for the software x87 emulator.

## Important APIs/Data Structures
Important entry points include `FPU_illegal()`, `FPU_printall()`, `FPU_exception()`, `real_1op_NaN()`, `real_2op_NaN()`, `arith_invalid()`, `FPU_divide_by_zero()`, `arith_overflow()`, `arith_underflow()`, `FPU_stack_overflow()`, `FPU_stack_underflow()`, and related helpers. The local `exception_names[]` table maps exception flags to human-readable names.

## Control Flow
`FPU_exception()` updates `partial_status`, applies control-word masking rules, and optionally reports/signals internal or unmasked faults. The NaN helpers inspect operand tags and payloads to decide between quiet propagation, default QNaN injection, or invalid-operation exceptions. Overflow/underflow and stack helpers build the architecturally expected masked result when the corresponding control-word bit allows it.

## Dependencies
Depends on emulator global state/macros from `fpu_emu.h` and `fpu_system.h`, status/control-word definitions, register constants, Linux signal support, and user access for diagnostic opcode dumps.

## Integration Points
Nearly every emulator execution path calls into this file when it encounters exceptional conditions. The internal error-code catalog also ties this file to `PARANOID` assertions across other C and assembly sources.

## Risks
This file defines the emulator's architectural corner-case behavior. Small mistakes in mask handling, NaN classification, or status-word bit setting would cascade into incorrect SIGFPE delivery or numerically wrong masked results.

## Test/Build Signals
There are no dedicated tests in the file, but it contains extensive diagnostic scaffolding and explicit internal-error numbering. Those numbered `EX_INTERNAL` codes are strong runtime-debug signals during emulation failures.
