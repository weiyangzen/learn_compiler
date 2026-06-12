# Research: sources/llvm-project/lldb/source/Plugins/ABI/AArch64/ABIMacOSX_arm64.h

## Purpose
Declares the Darwin/macOS arm64 ABI plugin class. It specializes `ABIAArch64` with Darwin calling-convention hooks, validation rules, plugin identity, and return-value support.

## Important APIs and Data Structures
- `ABIMacOSX_arm64` derives from `ABIAArch64`.
- Overrides include red-zone size, trivial-call setup, argument extraction, volatile register classification, CFA/code address validation, address fixing, and return-value read/write.
- Static plugin APIs include `Initialize`, `Terminate`, `CreateInstance`, and `GetPluginNameStatic`.
- The constructor is inherited privately through `using ABIAArch64::ABIAArch64` to force factory use.

## Control flow
Inline validation methods require CFA to be nonzero and 8-byte aligned, and code addresses to be 4-byte aligned. Other behavior is implemented in the `.cpp` file.

## Dependencies
Includes the AArch64 ABI base header, `ConstString`, and `lldb-private` declarations for thread, value list, compiler type, and register interfaces.

## Integration points
Used by the plugin manager and target ABI selection for Apple arm64 processes. The declared hooks are called by expression evaluation, unwinding, register save/restore logic, and return-value materialization.

## Risks
The header relaxes CFA alignment to 8 bytes for trap-handler scenarios despite the ABI's normal 16-byte stack-frame alignment, so unwinder tests should cover both normal and trap frames. Factory-only construction means tests need to use `CreateInstance` or friend-level access.

## Test/build signals
Build signal is successful compilation of the AArch64 ABI plugin. Runtime tests should verify plugin name/registration, address/CFA validation, factory selection, and all overridden ABI behaviors via Darwin arm64 targets or targeted unit tests.
