# Research: sources/llvm-project/lldb/include/lldb/Target/ABI.h

## Purpose
`ABI.h` defines LLDB's abstract ABI plugin interface. It centralizes target calling-convention behavior: trivial function calls, argument and return-value materialization, unwind plans, register volatility, address canonicalization, register metadata augmentation, stack-frame size policy, and architecture-specific memory permission overlays.

## Important APIs/Data Structures
The main type is `lldb_private::ABI`, a `PluginInterface` subclass. Important methods include `PrepareTrivialCall`, `GetArgumentValues`, `GetReturnValueObject`, `SetReturnValueObject`, `CreateFunctionEntryUnwindPlan`, `CreateDefaultUnwindPlan`, `RegisterIsVolatile`, `CallFrameAddressIsValid`, `CodeAddressIsValid`, `FixCodeAddress`, `FixDataAddress`, `AugmentRegisterInfo`, `FindPlugin`, and `GetMemoryPermissions`. `CallArgument` represents target literal values or host buffers for ABI-driven calls. `MemoryPermissions` describes an architecture permission overlay and its effective result.

The helper subclasses `RegInfoBasedABI` and `MCBasedABI` provide two register augmentation strategies: one based on LLDB `RegisterInfo` arrays and one based on `llvm::MCRegisterInfo`.

## Control Flow
Clients find an ABI with `FindPlugin(process_sp, arch)`, then call virtual methods through the selected plugin. Function-call setup flows through one of the `PrepareTrivialCall` overloads. Return handling calls the public `GetReturnValueObject` wrappers, which delegate to protected `GetReturnValueObjectImpl` methods. Register setup flows from `AugmentRegisterInfo` into either static register tables or MC register mappings, depending on subclass.

## Dependencies
The header depends on `PluginInterface`, `UnwindPlan`, `DynamicRegisterInfo`, `Status`, LLDB forward/private declarations, `llvm::ArrayRef`, `llvm::Type`, and `llvm::MCRegisterInfo`.

## Integration Points
This interface is consumed by process/thread call plans, expression evaluation, unwind code, register context setup, memory-region permission handling, and plugin discovery. ABI instances hold a weak `Process` reference and a required `MCRegisterInfo`.

## Risks
Incorrect address fixing can corrupt ARM/Thumb-style code address handling. Bad unwind plans or volatility metadata can break backtraces. `GetProcessSP` may return empty because the ABI stores a weak pointer. The non-pure LLVM-IR `PrepareTrivialCall` overload defaults to failure, so plugins that need it must override it.

## Test/Build Signals
Build health depends on concrete ABI plugins implementing pure virtual methods. Useful tests are expression calls, return-value extraction, stack unwinding, register numbering, and memory permission overlay behavior on architectures that support protection keys or tagged permission schemes.
