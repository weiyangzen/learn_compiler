# Research: sources/llvm-project/lldb/source/Plugins/ABI/AArch64/ABIAArch64.h

## Purpose
Declares the shared AArch64 ABI base class for LLDB. It defines the public plugin lifecycle and address/unwind overrides while leaving low-level address fixing and register mapping hooks protected for subclasses.

## Important APIs and Data Structures
- `ABIAArch64` derives from `lldb_private::MCBasedABI`.
- Public overrides include `FixCodeAddress`, `FixDataAddress`, `CreateFunctionEntryUnwindPlan`, and `CreateDefaultUnwindPlan`.
- Protected overrides include `GetEHAndDWARFNums`, `GetMCName`, `GetGenericNum`, and `AugmentRegisterInfo`.
- `FixAddress` is a protected virtual hook that defaults to returning the input unchanged.

## Control flow
The header itself declares contracts; runtime control is in `ABIAArch64.cpp` and subclasses such as `ABIMacOSX_arm64`.

## Dependencies
Includes `lldb/Target/ABI.h` for `MCBasedABI`, unwind plan types, and register info interfaces.

## Integration points
Inherited by concrete AArch64 ABI plugins. Process and target ABI selection use these methods to normalize addresses, map registers, and build fallback unwind plans.

## Risks
Subclasses that need address masking must override `FixAddress` or the public fix methods; the base hook is a no-op. Header changes ripple into all AArch64 ABI plugins.

## Test/build signals
Build all AArch64 ABI plugins after signature changes. Runtime tests should instantiate concrete subclasses and exercise inherited register mapping/unwind/address behavior.
