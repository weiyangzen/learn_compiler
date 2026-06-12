# Research: sources/llvm-project/lldb/source/Plugins/ABI/PowerPC/ABISysV_ppc.h

## Purpose
Declares the LLDB ABI plugin for 32-bit PowerPC System V targets. It exposes the standard ABI hooks and target-specific validation policy used by the implementation.

## Important APIs/data structures
- `class ABISysV_ppc : public lldb_private::RegInfoBasedABI`.
- Overrides include red-zone size, trivial calls, argument values, return values, unwind plans, register volatility, and register info access.
- Static plugin functions are `Initialize`, `Terminate`, `CreateInstance`, and `GetPluginNameStatic`.
- Protected helpers include `CreateRegisterMapIfNeeded`, `GetReturnValueObjectSimple`, and `RegisterIsCalleeSaved`.

## Control flow
The object is constructed via `CreateInstance`. LLDB calls the virtual hooks during expression evaluation, inferior calls, return-value materialization, and unwinding. `GetPluginName` returns `sysv-ppc`.

Inline validation relaxes stack-frame alignment to 8 bytes despite the comment noting a 16-byte ABI requirement. This permits unwinding through trap-handler frames that may not preserve full alignment. `CodeAddressIsValid` returns true for all values, with the comment noting PowerPC opcodes are not treated as fixed-width for this validation.

## Dependencies
Includes `lldb/Target/ABI.h` and `lldb/lldb-private.h`. It references LLDB `Thread`, `ValueList`, `Status`, `StackFrameSP`, `ValueObjectSP`, `CompilerType`, `UnwindPlanSP`, `RegisterInfo`, `ProcessSP`, and `ArchSpec`.

## Integration points
Implemented by `ABISysV_ppc.cpp`, compiled into `lldbPluginABIPowerPC`, and initialized through the family-level `ABIPowerPC` coordinator. Register mappings and unwind behavior integrate through `RegInfoBasedABI`.

## Risks
The permissive `CodeAddressIsValid` means bad PCs are not filtered here. CFA alignment is intentionally relaxed, which can hide ABI violations. The declared `CreateRegisterMapIfNeeded` helper has no visible behavior in this header and should be checked before interface changes.

## Test/build signals
Compile-time override matching validates the declaration. Runtime signals should cover plugin selection for `ppc`, relaxed CFA behavior, all-code-address acceptance, and dispatch of the call, return, and unwind hooks.
