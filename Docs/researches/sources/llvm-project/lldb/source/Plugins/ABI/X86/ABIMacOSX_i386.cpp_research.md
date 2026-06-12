# Research: sources/llvm-project/lldb/source/Plugins/ABI/X86/ABIMacOSX_i386.cpp

## Purpose
This file implements LLDB's Darwin i386 ABI plugin. It handles Mac OS X/iOS/watchOS/tvOS i386 plugin selection, stack-based trivial-call setup, simple argument reading, scalar return-value injection/extraction, unwind-plan generation, callee-saved register classification, and plugin lifecycle.

## Important APIs/data structures
The file defines `LLDB_PLUGIN_DEFINE(ABIMacOSX_i386)`, a small register-number enum for i386 registers, and implementations of `GetRedZoneSize`, `CreateInstance`, `PrepareTrivialCall`, `GetArgumentValues`, `SetReturnValueObject`, `GetReturnValueObjectImpl`, `CreateFunctionEntryUnwindPlan`, `CreateDefaultUnwindPlan`, `RegisterIsVolatile`, `RegisterIsCalleeSaved`, `Initialize`, and `Terminate`.

Important registers are `eax` for 32-bit integer/pointer returns, `edx:eax` for 64-bit integer-like returns, `esp` for stack pointer, `eip` for PC, and `ebp` for default frame-pointer unwinding.

## Control flow
`CreateInstance` accepts i386 only when the triple is Darwin-family (`isMacOSX`, `isiOS`, `isWatchOS`, or `isTvOS`). `PrepareTrivialCall` pushes arguments on the target stack in reverse order, pushes the return address, writes the new SP, and writes PC to the function address.

`GetArgumentValues` reads integer and pointer arguments from stack slots. `SetReturnValueObject` supports integer and pointer returns in `eax` and `edx:eax`; other types report unsupported. `GetReturnValueObjectImpl` extracts integer, pointer, and enum-like results from `eax`/`edx`. The unwind plans model the normal i386 return address at CFA-4 for function entry and an `ebp`-based frame for the default plan.

## Dependencies
The implementation depends on the shared `ABIX86_i386` base, LLDB `Thread`, `RegisterContext`, `Process`, `UnwindPlan`, `Value`, `ValueObjectConstResult`, `CompilerType`, `RegisterValue`, `Status`, `PluginManager`, and LLVM `Triple`.

## Integration points
The plugin registers as `abi.macosx-i386` with description `Mac OS X ABI for i386 targets`. It is part of the X86 ABI plugin family and relies on common x86 i386 register infrastructure through `ABIX86_i386`.

## Risks
This implementation is intentionally narrower than the SysV i386 file: floating-point and vector return extraction are not handled here. It only applies to Darwin-family triples, so incorrect triple classification can select the wrong i386 ABI. Stack argument placement assumes simple word-sized argument values.

## Test/build signals
Signals include successful X86 ABI plugin builds, plugin selection for Darwin i386 but not non-Darwin i386, expression calls with stack arguments, integer/pointer return extraction and injection, and i386 unwind behavior at function entry and with frame pointers.
