# Research: sources/llvm-project/bolt/test/runtime/RISCV/instrumentation-ind-call.c

## Purpose
This test validates RISC-V BOLT instrumentation of an indirect call through a C function pointer.

## Important APIs and Data Structures
Important APIs are `func_ptr`, `add`, and `main`. The expected callsite is a RISC-V `jalr` through the function pointer.

## Control Flow
The program is compiled, instrumented, executed to emit fdata, then optimized with that fdata while printing finalized `main` so FileCheck can inspect the call profile.

## Dependencies
It depends on RISC-V code generation, BOLT runtime instrumentation, fdata collection, and FileCheck.

## Integration Points
It integrates indirect-call target profiling with RISC-V backend support.

## Risks
Instrumentation must preserve registers and correctly attribute the indirect target to `add`; backend disassembly changes can affect FileCheck.

## Test/Build Signals
Signals are program output `The sum is: 30` and finalized BOLT output showing `jalr a2 # CallProfile: 1` with target `{ add: 1 }`.
