# Research: sources/llvm-project/lldb/source/Plugins/ABI/Mips/ABISysV_mips64.h

## Purpose
Declares the LLDB ABI plugin class for MIPS64 System V targets. The header exposes the plugin hooks and embeds MIPS64-specific address validation policy.

## Important APIs/data structures
- `class ABISysV_mips64 : public lldb_private::RegInfoBasedABI`.
- Public overrides cover call preparation, argument retrieval, return setting/extraction, unwind-plan creation, volatility, red-zone size, and register metadata.
- `IsSoftFloat` declares the helper used by return extraction.
- `GetPluginNameStatic` returns `sysv-mips64`.
- Private construction through the inherited `RegInfoBasedABI` constructor encourages creation through `CreateInstance`.

## Control flow
LLDB loads this ABI through `Initialize` and `CreateInstance`. After creation, the object is driven by LLDB's standard ABI virtual methods. Inline `CallFrameAddressIsValid` relaxes the ABI's nominal 16-byte frame alignment to 8 bytes so asynchronous trap handlers with imperfect alignment do not prematurely terminate unwinding. Inline `CodeAddressIsValid` requires 4-byte instruction alignment.

## Dependencies
Includes `lldb/Target/ABI.h` and `lldb/lldb-private.h`. It references LLDB smart pointers and private types such as `ProcessSP`, `Thread`, `ValueList`, `Status`, `StackFrameSP`, `CompilerType`, `UnwindPlanSP`, and `RegisterInfo`, plus LLVM `ArrayRef` and `StringRef`.

## Integration points
The declarations match the implementation in `ABISysV_mips64.cpp` and the MIPS CMake plugin target. The ABI object integrates with LLDB expression evaluation for inferior calls, register-context-backed return values, and fallback unwind planning.

## Risks
The relaxed CFA validation is a deliberate compatibility choice and should not be tightened without testing signal/trap unwinding. Code-address validation rejects non-4-byte-aligned addresses, unlike the 32-bit MIPS header's MicroMIPS allowance. Declared helper `CreateRegisterMapIfNeeded` is not a visible behavior in this header and should be checked before interface cleanup.

## Test/build signals
Compiler override checks are the primary build signal. Runtime signals should cover plugin selection for MIPS64 triples, CFA zero/alignment rejection, PC alignment rejection, and dispatch of call/return/unwind hooks through LLDB expression and stack unwinding tests.
