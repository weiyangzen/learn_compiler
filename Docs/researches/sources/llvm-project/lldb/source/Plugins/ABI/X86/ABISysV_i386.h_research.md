# Research: sources/llvm-project/lldb/source/Plugins/ABI/X86/ABISysV_i386.h

## Purpose
This header declares LLDB's non-Darwin i386 System V ABI class. It defines the virtual ABI interface for stack-based calls, argument retrieval, return values, unwind plans, register volatility, stack/code address validation, and plugin lifecycle.

## Important APIs/data structures
`ABISysV_i386` derives from `ABIX86_i386`. It overrides `GetRedZoneSize`, `PrepareTrivialCall`, `GetArgumentValues`, `SetReturnValueObject`, `GetReturnValueObjectImpl`, `CreateFunctionEntryUnwindPlan`, `CreateDefaultUnwindPlan`, `RegisterIsVolatile`, `CallFrameAddressIsValid`, and `RegisterIsCalleeSaved`.

Static plugin APIs are `Initialize`, `Terminate`, `CreateInstance`, and `GetPluginNameStatic`, returning `sysv-i386`. Private helper `GetReturnValueObjectSimple` handles scalar/vector return extraction before larger return-by-address logic.

## Control flow
The implementation creates instances for non-Darwin i386 triples. `CallFrameAddressIsValid` enforces 16-byte CFA alignment for the SysV i386 ABI. `CodeAddressIsValid` rejects only null addresses. Expression calls and return handling flow through the methods declared here and implemented in the `.cpp`.

## Dependencies
The header includes `Plugins/ABI/X86/ABIX86_i386.h`, `lldb/Target/Process.h`, and private LLDB declarations. It references LLDB ABI types for threads, values, frames, compiler types, unwind plans, registers, architecture specs, and processes.

## Integration points
This class is part of the X86 ABI plugin set and shares the `ABIX86_i386` base with the Darwin i386 ABI. It is registered as `sysv-i386` and selected by `CreateInstance` for non-Darwin i386 targets.

## Risks
The stack alignment rule must match the selected System V ABI behavior. The class supports more return-value forms than the Darwin i386 ABI, so implementation and tests must cover x87 and vector cases. Direct inherited construction could bypass the non-Darwin factory guard.

## Test/build signals
Compile-time signals include correct override matching against `ABIX86_i386`. Runtime checks should cover plugin registration, non-Darwin-only selection, CFA alignment validation, simple and complex return-value handling, and unwind-plan dispatch.
