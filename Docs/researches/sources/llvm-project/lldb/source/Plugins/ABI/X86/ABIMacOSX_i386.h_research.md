# Research: sources/llvm-project/lldb/source/Plugins/ABI/X86/ABIMacOSX_i386.h

## Purpose
This header declares LLDB's Darwin i386 ABI class. It exposes ABI hooks for call setup, argument retrieval, return-value handling, unwind plans, register volatility, stack/code address validation, and plugin lifecycle.

## Important APIs/data structures
`ABIMacOSX_i386` derives from `ABIX86_i386`. It overrides `GetRedZoneSize`, `PrepareTrivialCall`, `GetArgumentValues`, `SetReturnValueObject`, `CreateFunctionEntryUnwindPlan`, `CreateDefaultUnwindPlan`, `RegisterIsVolatile`, `CallFrameAddressIsValid`, `GetReturnValueObjectImpl`, and `RegisterIsCalleeSaved`.

Static lifecycle functions are `Initialize`, `Terminate`, `CreateInstance`, and `GetPluginNameStatic`, returning `abi.macosx-i386`. The protected `FixCodeAddress` helper maps `stmm` register names to `st` through `MapRegisterName`, matching x87 naming expectations in this ABI family.

## Control flow
Factory creation filters Darwin-family i386 targets in the implementation. `CallFrameAddressIsValid` enforces 16-byte alignment for Darwin i386 stack frames. `CodeAddressIsValid` rejects only null addresses. The implementation fills in stack argument placement, return-value extraction, and unwind plans.

## Dependencies
The header includes `Plugins/ABI/X86/ABIX86_i386.h`, `lldb/Target/Process.h`, and `lldb/lldb-private.h`. It references standard LLDB ABI types for threads, value lists, frames, values, compiler types, unwind plans, registers, processes, and architecture specs.

## Integration points
This declaration connects the Darwin i386 ABI implementation to the common X86 i386 base class. Plugin registration exposes it under `abi.macosx-i386`, and the base class supplies shared i386 register metadata and helpers.

## Risks
The 16-byte CFA alignment rule is stricter than older non-Darwin i386 expectations. The `FixCodeAddress` naming adjustment is small but important for x87 register naming compatibility. Direct inherited construction could bypass Darwin triple filtering.

## Test/build signals
Compile-time signals include override compatibility with `ABIX86_i386`. Runtime checks should cover plugin-name registration, Darwin-only factory selection, CFA alignment validation, and x87 register-name mapping behavior where applicable.
