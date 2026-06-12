# Research: sources/llvm-project/lldb/source/Plugins/ABI/Mips/ABISysV_mips.h

## Purpose
Declares the 32-bit MIPS System V ABI class used by LLDB. The header defines the ABI plugin interface surface and target-specific validation rules for 32-bit MIPS code and call-frame addresses.

## Important APIs/data structures
- `class ABISysV_mips : public lldb_private::RegInfoBasedABI` is the central ABI type.
- Overrides cover red-zone size, trivial calls, argument retrieval, return-value setting/extraction, unwind plans, register volatility, and register-table access.
- Static plugin APIs are `Initialize`, `Terminate`, `CreateInstance`, and `GetPluginNameStatic`.
- Protected helpers are `CreateRegisterMapIfNeeded`, `GetReturnValueObjectSimple`, and `RegisterIsCalleeSaved`.
- `IsSoftFloat(uint32_t fp_flag)` exposes ABI FP-mode testing for implementation logic.

## Control flow
LLDB obtains an instance through `CreateInstance` rather than direct construction; the private inherited constructor enforces that pattern. Once instantiated, LLDB calls the virtual ABI hooks from expression evaluation, call injection, return-value materialization, and unwinding paths. `GetPluginName` returns the static plugin name `sysv-mips`.

Inline validation is part of the header: `CallFrameAddressIsValid` rejects zero CFAs and CFAs not aligned to 8 bytes. `CodeAddressIsValid` accepts any value fitting in 32 bits and deliberately does not require instruction alignment because MicroMIPS function calls may set bit zero.

## Dependencies
The header depends on `lldb/Target/ABI.h` for `RegInfoBasedABI` and ABI virtual declarations, plus `lldb/lldb-private.h` for LLDB private forward declarations. It references `Thread`, `ValueList`, `Status`, `StackFrameSP`, `ValueObjectSP`, `CompilerType`, `UnwindPlanSP`, `RegisterInfo`, `ProcessSP`, `ArchSpec`, and `llvm::ArrayRef/StringRef`.

## Integration points
The class plugs into LLDB's ABI discovery through `PluginManager` in the `.cpp` implementation. It integrates with MIPS process/register plugins through the register info array returned from `GetRegisterInfoArray` and generic register-number mappings used by LLDB expression calls and unwinding.

## Risks
Header-level CFA validation relaxes the nominal ABI alignment to 8 bytes; this is intentional for trap handling but could allow frames that a stricter ABI checker would reject. Code-address validation only checks 32-bit range and may permit non-code addresses. The declared `CreateRegisterMapIfNeeded` helper is not visibly implemented in this file, so maintainers must confirm whether it is inherited, obsolete, or intentionally unused before changing the interface.

## Test/build signals
Compilation validates that all declared overrides match `RegInfoBasedABI`. Runtime signals should cover plugin name lookup, target selection for `mips`/`mipsel`, CFA validation around zero/aligned/unaligned values, MicroMIPS low-bit PC acceptance, and ABI hook dispatch through expression calls and unwinding.
