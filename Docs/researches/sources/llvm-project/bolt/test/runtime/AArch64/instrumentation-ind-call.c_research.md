# Research: sources/llvm-project/bolt/test/runtime/AArch64/instrumentation-ind-call.c

## Purpose
This test validates AArch64 BOLT runtime instrumentation for indirect calls, including calls through a C function pointer and a hand-written `blr x0` inline assembly sequence.

## Important APIs and Data Structures
Important APIs are `func_ptr`, `add`, `getConst`, `foo`, and `main`. It also checks instrumentation helper symbols `__bolt_instr_ind_call_handler` and `__bolt_instr_ind_call_handler_func`.

## Control Flow
The test builds a non-PIE executable, confirms the original indirect call shape, instruments it, disassembles `main`, `foo`, and helper functions, runs the instrumented binary, then applies collected fdata and checks final call profiles.

## Dependencies
It depends on BOLT runtime instrumentation support, AArch64 disassembly, fdata generation, clang, FileCheck, and Linux execution.

## Integration Points
It integrates runtime profile collection with indirect-call target attribution and later profile-guided optimization.

## Risks
Instrumentation must preserve original argument/target registers and LR while calling the runtime handler. Inline assembly increases risk because target registers differ from compiler-generated indirect calls.

## Test/Build Signals
Signals are nonzero indirect call descriptors, expected save/restore instrumentation sequences, output `The sum is: 30`, and final call profiles for `getConst` and `add`.
