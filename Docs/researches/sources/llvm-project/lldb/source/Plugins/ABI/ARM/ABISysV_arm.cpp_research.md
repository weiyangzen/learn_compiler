# Research: sources/llvm-project/lldb/source/Plugins/ABI/ARM/ABISysV_arm.cpp

## Purpose
Implements LLDB's SysV ABI support for non-Apple 32-bit ARM and Thumb targets. It owns register metadata, expression-call argument placement, argument extraction, return-value decoding and setting, unwind plans, register volatility, and plugin lifecycle.

## Important APIs/data structures
The file defines a large `g_register_infos` table for ARM integer, status, VFP, and NEON registers and implements `ABISysV_arm`. Major methods are `CreateInstance`, `PrepareTrivialCall`, `GetArgumentValues`, `IsArmHardFloat`, `GetReturnValueObjectImpl`, `SetReturnValueObject`, `CreateFunctionEntryUnwindPlan`, `CreateDefaultUnwindPlan`, and `RegisterIsVolatile`. Helper `GetReturnValuePassedInMemory` reconstructs stack-returned aggregate/vector data from the address in `r0`.

## Control flow
`CreateInstance` accepts non-Apple `arm` and `thumb` triples. `PrepareTrivialCall` writes up to four arguments to generic argument registers, spills extras to an 8-byte-aligned stack, resolves ARM/Thumb callable addresses, sets LR, SP, CPSR Thumb state, and PC. `GetArgumentValues` reads simple integer/pointer/reference values from `r0` through `r3`, then stack memory. Return extraction handles integer, pointer, vector, float, complex-float-like aggregate, homogeneous aggregate, hard-float VFP register returns, and memory returns. Return setting is limited to simple integer/pointer values up to 64 bits in `r0`/`r1`.

## Dependencies
The implementation depends on LLVM triple parsing and LLDB address, process, target, thread, register, unwind, compiler-type, data-buffer, scalar, status, and value-object APIs. It uses ARM CPSR masks, DWARF register constants, and `ArchSpec::eARM_abi_hard_float`.

## Integration points
The plugin registers as `SysV-arm` and is initialized by `ABIARM`. It is selected for non-Apple ARM/Thumb targets and participates in expression evaluation, return-value materialization, frame unwinding, and caller/callee-save analysis.

## Risks
The file encodes many ABI cases manually, making regressions likely around hard-float homogeneous aggregates, Thumb CPSR state, memory-return reconstruction, and vector sizes. Default unwind has a TODO for Thumb-specific behavior and assumes an `r11` frame-pointer layout.

## Test/build signals
Build coverage comes from `lldbPluginABIARM`. Strong test signals include non-Apple ARM and Thumb trivial calls, stack-spilled arguments, soft-float vs hard-float scalar returns, homogeneous aggregate returns, memory-returned large aggregates, and default unwind behavior with `r11` frame chains.
