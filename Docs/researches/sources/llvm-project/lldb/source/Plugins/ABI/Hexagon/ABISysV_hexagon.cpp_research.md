# Research: sources/llvm-project/lldb/source/Plugins/ABI/Hexagon/ABISysV_hexagon.cpp

## Purpose
Implements LLDB's SysV ABI plugin behavior for Hexagon targets. It provides register metadata, non-JIT expression-call setup, limited LLVM-IR return-value extraction, unwind plans, volatility rules, and plugin registration.

## Important APIs/data structures
The file defines a large `g_register_infos` table and implements `ABISysV_hexagon`. Important methods include `GetRegisterInfoArray`, `CreateInstance`, two `PrepareTrivialCall` overloads, `GetReturnValueObjectImpl(llvm::Type&)`, `CreateFunctionEntryUnwindPlan`, `CreateDefaultUnwindPlan`, `RegisterIsVolatile`, and `RegisterIsCalleeSaved`.

## Control flow
`CreateInstance` accepts only `llvm::Triple::hexagon`. The legacy simple trivial-call overload returns false. The LLVM-prototype overload copies host data arguments to target memory, assumes one register argument for variadic calls, otherwise uses up to six registers, spills remaining arguments to an 8-byte-aligned stack, and writes PC, RA, and SP. Return extraction for LLVM IR reads `R0` for void, integer, and pointer results, masking integer widths when possible. Function-entry unwind treats the previous PC as RA; the default unwind assumes FP-based saved FP/PC locations.

## Dependencies
The implementation depends on LLVM IR type APIs, target parsing through architecture checks, and LLDB process, register, unwind, thread, value, status, and value-object APIs. It uses `RegInfoBasedABI` register table augmentation via the paired header.

## Integration points
The plugin registers as `sysv-hexagon` and is built by `lldbPluginABIHexagon`. Its specialized LLVM-IR trivial-call path integrates with expression evaluation that supplies `ABI::CallArgument` values. Unwind plans integrate with LLDB's fallback unwinder for function entry and frame-pointer-based frames.

## Risks
Several standard ABI methods are stubs: argument extraction, setting return values, and compiler-type return extraction do not provide substantive behavior. Variadic-call handling assumes one fixed register parameter, which is explicitly called out as a compromise. Stack/register argument layout is 32-bit oriented and does not fully model 64-bit values.

## Test/build signals
Build coverage comes from `lldbPluginABIHexagon`. Runtime signals include ABI selection for Hexagon triples, expression calls with more than six arguments, variadic expression calls, LLVM IR integer/pointer return values from `R0`, and fallback unwinding through RA/FP rules.
