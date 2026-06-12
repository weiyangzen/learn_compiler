# Research: sources/llvm-project/lldb/source/Plugins/ABI/X86/ABIWindows_x86_64.cpp

## Purpose
Implements LLDB's Windows x86_64 ABI plugin. It handles Windows-specific argument registers, lack of red zone, return values, default unwind rules, callee-saved register policy, and generic register mapping.

## Important APIs and Data Structures
`ABIWindows_x86_64` is registered as `windows-x86_64`. Core methods mirror the SysV implementation: `CreateInstance`, `PrepareTrivialCall`, `GetArgumentValues`, `SetReturnValueObject`, `GetReturnValueObjectSimple`, `GetReturnValueObjectImpl`, unwind-plan creators, `RegisterIsCalleeSaved`, and `GetGenericNum`. The local `dwarf_regnums` enum includes GPR, XMM, ST/MM, YMM, and bounds-register DWARF IDs used by unwind code. Aggregate return helpers flatten `CompilerType` fields and reconstruct small returned structures from `rax`.

## Control flow
`CreateInstance` accepts `x86_64` triples whose OS is Windows. `PrepareTrivialCall` writes up to four arguments into generic argument registers, aligns SP, pushes the return address, and writes PC/SP. `GetArgumentValues` reads integer and pointer arguments from the four Windows argument registers and then from stack memory. Return-value handling first tries integer, pointer, float, and vector simple paths; aggregate handling treats non-power-of-two or >64-bit structures as memory returns and otherwise copies fields from `rax`.

## Dependencies
Uses LLVM `StringSwitch`, `STLExtras`, and `Triple`, plus LLDB plugin, module, process, target, register-context, stack-frame, unwind-plan, data-extractor, status, logging, and value-object APIs. It is compiled into `lldbPluginABIX86` beside the other X86 ABI implementations.

## Integration points
Initialized and terminated through `ABIX86`. Expression evaluation uses this ABI on Windows targets for register argument placement. Return-value materialization feeds expression results and frame inspection. The plugin's register mapping maps Windows argument order to `rcx`, `rdx`, `r8`, and `r9`.

## Risks
Trivial calls reject more than four arguments and do not model stack argument setup or Windows shadow space in detail. Default unwind comments note that Windows x64 usually uses `.pdata`, while this fallback resembles SysV frame-pointer unwinding. Struct return support is narrow and uses `rax` heuristics for memory returns. Floating return setting rejects values larger than 64 bits.

## Test/Build Signals
Build success for `lldbPluginABIX86` verifies syntax and ABI interface conformance. Runtime signals include expression calls on Windows x64, correct generic register mapping for argument reads, scalar and small-struct return-value tests, and fallback unwinding when platform unwind metadata is unavailable.
