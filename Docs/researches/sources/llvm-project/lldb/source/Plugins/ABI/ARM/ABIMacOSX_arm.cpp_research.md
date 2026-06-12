# Research: sources/llvm-project/lldb/source/Plugins/ABI/ARM/ABIMacOSX_arm.cpp

## Purpose
Implements LLDB's Apple ARM ABI plugin for 32-bit ARM and Thumb targets. It supplies the Apple-specific register metadata, expression-call setup, argument extraction, return-value handling, unwind defaults, volatility rules, and plugin registration.

## Important APIs/data structures
The file defines a large `g_register_infos` table for ARM core, VFP, and NEON registers and implements `ABIMacOSX_arm`. Important methods include `CreateInstance`, `PrepareTrivialCall`, `GetArgumentValues`, `IsArmv7kProcess`, `GetReturnValueObjectImpl`, `SetReturnValueObject`, unwind-plan creation, and `RegisterIsVolatile`.

## Control flow
`CreateInstance` accepts Apple vendor triples for `arm` or `thumb`. `PrepareTrivialCall` places the first four arguments in `r0` through `r3`, spills remaining arguments to a 16-byte-aligned stack, canonicalizes return and function addresses for ARM/Thumb mode, updates CPSR Thumb and IT bits, aligns SP, and writes LR/PC/SP. `GetArgumentValues` reads simple integer/pointer/reference values from registers and stack. Return extraction supports integer and pointer values, with special `armv7k` handling for 128-bit values returned in `r0` through `r3`. Return setting writes up to 64-bit simple values, and up to 16 bytes for `armv7k`.

## Dependencies
The implementation depends on LLVM triple parsing and LLDB address, plugin, value, process, register, target, thread, unwind, scalar/status, and value-object APIs. It relies on CPSR masks and DWARF register constants defined in the source's register table area.

## Integration points
The plugin registers as `macosx-arm` through `PluginManager` and is initialized by `ABIARM`. It integrates with expression evaluation, Apple ARM/Thumb address handling, frame unwinding, and return-object synthesis.

## Risks
Floating-point and aggregate return support is much narrower than the SysV variant. Thumb state correctness depends on `Address::GetCallableLoadAddress` and CPSR writes. Apple watchOS-style `armv7k` paths have distinct return conventions and need targeted coverage.

## Test/build signals
Build coverage comes from `lldbPluginABIARM`. Runtime tests should exercise Apple ARM ABI selection, ARM and Thumb expression calls, 16-byte stack alignment, `armv7k` 128-bit returns, and default unwind recovery using `r7` as frame pointer.
