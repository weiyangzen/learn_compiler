# Research: sources/llvm-project/lldb/source/Plugins/ABI/AArch64/ABIAArch64.cpp

## Purpose
Implements shared AArch64 ABI behavior for LLDB. It registers platform-specific AArch64 ABI plugins, fixes pointer-auth/top-byte-addressed code and data addresses using process masks, maps register names/numbers, augments dynamic register descriptions with partial-register aliases, and creates fallback unwind plans.

## Important APIs and Data Structures
- `Initialize`/`Terminate` delegate plugin lifecycle to SysV and macOS arm64 ABIs.
- `FixCodeAddress` and `FixDataAddress` consult process address masks and high-memory masks before calling virtual `FixAddress`.
- `GetEHAndDWARFNums`, `GetMCName`, and `GetGenericNum` map AArch64 register naming across LLDB/MC/DWARF/EH/generic schemes.
- `AugmentRegisterInfo` adds aliases such as `x31`, `wN`, `sN`, `dN`, and SVE-derived `vN` views.
- `CreateFunctionEntryUnwindPlan` and `CreateDefaultUnwindPlan` provide generic-register unwind fallbacks.

## Control flow
Address fixing checks process masks and bit 55 to choose normal or high-memory masks. Register augmentation first lets `MCBasedABI` augment data, scans existing registers to find x/v/z register indices, aborts if subregisters already exist, then adds supplementary partial registers if full register sizes match. Unwind plan creation fills one row with CFA/register recovery rules and metadata.

## Dependencies
Includes AArch64 ABI variants, ARM64 DWARF/EH register utility headers, `PluginManager`, `Process`, `DynamicRegisterInfo`, and LLVM helpers.

## Integration points
Base class for Darwin and SysV AArch64 ABI implementations. Used by process plugins, register contexts, unwinding, expression calls, and register display.

## Risks
Partial-register augmentation intentionally aborts if any subregisters are already present; mixed remote register descriptions may miss aliases. Address-mask behavior depends on process-provided masks and can be overridden by subclasses. The file header comment says `AArch66.h`, which is cosmetic but misleading.

## Test/build signals
Signals include ABI plugin registration tests, AArch64 register-info augmentation tests with x/v/z/SVE layouts, pointer-auth/TBI address-fixing tests, and unwinder tests using function-entry/default plans.
