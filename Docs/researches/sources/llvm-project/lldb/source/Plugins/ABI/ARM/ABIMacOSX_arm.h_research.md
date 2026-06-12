# Research: sources/llvm-project/lldb/source/Plugins/ABI/ARM/ABIMacOSX_arm.h

## Purpose
Declares LLDB's Apple 32-bit ARM ABI plugin class, including call setup, return-value, unwind, register, and address-validation hooks.

## Important APIs/data structures
`ABIMacOSX_arm` derives from `RegInfoBasedABI`. It overrides `PrepareTrivialCall`, `GetArgumentValues`, `SetReturnValueObject`, `GetReturnValueObjectImpl`, unwind-plan creation, register volatility, `GetRegisterInfoArray`, `GetRedZoneSize`, and address validation. It adds `IsArmv7kProcess` for Apple watch ABI return behavior.

## Control flow
The header's inline CFA validator requires nonzero 4-byte-aligned stack frame addresses. `CodeAddressIsValid` accepts any 32-bit address because Thumb mode may use bit zero. `FixCodeAddress` strips bit zero before using code addresses. Construction is routed through `CreateInstance`.

## Dependencies
The header depends on `lldb/Target/ABI.h` and LLDB private declarations. It references `Thread`, `ValueList`, `StackFrameSP`, `ValueObjectSP`, `UnwindPlanSP`, `RegisterInfo`, `ProcessSP`, and `ArchSpec`.

## Integration points
The plugin name is `macosx-arm`. The class is initialized by the ARM ABI aggregator and built with the SysV ARM variant in `lldbPluginABIARM`.

## Risks
The inline code-address policy deliberately does not enforce instruction alignment, so invalid but 32-bit-sized addresses may pass early validation. Correctness of Thumb calls depends on the implementation updating CPSR consistently after `FixCodeAddress` strips the mode bit.

## Test/build signals
Compilation verifies conformance with `RegInfoBasedABI`. Runtime tests should confirm Apple-vendor ABI selection, Thumb bit stripping, CFA rejection of zero/unaligned values, and `armv7k` detection through target architecture core.
