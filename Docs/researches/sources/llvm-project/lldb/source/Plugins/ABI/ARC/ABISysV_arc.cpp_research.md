# Research: sources/llvm-project/lldb/source/Plugins/ABI/ARC/ABISysV_arc.cpp

## Purpose
Implements LLDB's SysV ABI support for ARC targets. It supplies ARC DWARF register metadata, non-JIT expression call preparation, simple return-value reading/writing, function-entry unwind behavior, volatility classification, and plugin registration.

## Important APIs/data structures
The file defines an ARC DWARF register enum and `std::array<RegisterInfo, 64>` with generic mappings for `r0` through `r7`, `fp`, `sp`, `blink`, `pc`, and `status32`. `ABISysV_arc` implements `GetRegisterInfoArray`, `IsRegisterFileReduced`, two `PrepareTrivialCall` overloads, `SetReturnValueObject`, return-value helpers for `CompilerType` and LLVM `Type`, `CreateFunctionEntryUnwindPlan`, `RegisterIsVolatile`, `Initialize`, and `Terminate`.

## Control flow
`CreateInstance` accepts only `llvm::Triple::arc`. The legacy address-array trivial-call path returns false; the LLVM-IR call path obtains PC/RA/SP registers, copies host-backed argument payloads to target stack memory, chooses four or eight argument registers depending on the `rf_build` register, writes register arguments in little-endian words, spills the rest to the stack, then writes PC, return address, and SP. Return setting supports integer and pointer-like values up to two 32-bit registers. Return extraction reads `r0` and optionally `r1`, converts integer, pointer, and simple float results, and emits a `ValueObjectConstResult`.

## Dependencies
The implementation depends on LLVM `DerivedTypes`, math alignment helpers, triple parsing, and LLDB plugin, process, register, target, stack-frame, thread, status, and value-object APIs. `ValueObjectMemory` and `ValueObjectRegister` are included for value handling context, though the visible implementation mostly emits constant results.

## Integration points
The plugin registers as `sysv-arc` and is built by `lldbPluginABIARC`. The LLVM-IR `PrepareTrivialCall` and `GetReturnValueObjectImpl(llvm::Type&)` paths integrate with GDB-style non-JIT function calls. Register metadata integrates with `RegInfoBasedABI` to augment process-supplied register contexts.

## Risks
`GetArgumentValues`, default unwind plans, and legacy trivial calls are unimplemented. The argument-layout implementation assumes little-endian 32-bit words and mutates const call arguments to replace host data with target pointers. Reduced-register-file detection caches a value that may be incorrect if register contexts differ across process lifetime.

## Test/build signals
Build coverage comes from `lldbPluginABIARC`. Runtime signals include selecting `sysv-arc` for ARC triples, successful non-JIT expression calls with register and stack arguments, return extraction for integer/pointer/float LLVM IR types, and unwind behavior at function entry where `pc` is recovered from `blink`.
