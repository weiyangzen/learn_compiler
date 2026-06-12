# Research: sources/llvm-project/lldb/source/Plugins/ABI/Mips/ABISysV_mips.cpp

## Purpose
Implements LLDB's 32-bit MIPS System V ABI plugin. The file defines register metadata, plugin registration, trivial function-call setup, return-value extraction/setting, stack-frame validation support through unwind plans, and register volatility rules for `mips` and `mipsel` targets.

## Important APIs/data structures
- `LLDB_PLUGIN_DEFINE(ABISysV_mips)` exposes the plugin identity to LLDB's plugin system.
- `enum dwarf_regnums` maps MIPS integer/special registers to DWARF register numbers.
- `g_register_infos` is the ABI register table for 32-bit general, floating-point, and special registers; `GetRegisterInfoArray` returns it to `RegInfoBasedABI`.
- `CreateInstance` accepts only `llvm::Triple::mips` and `llvm::Triple::mipsel`.
- `PrepareTrivialCall`, `SetReturnValueObject`, `GetReturnValueObjectImpl`, `CreateFunctionEntryUnwindPlan`, `CreateDefaultUnwindPlan`, and `RegisterIsVolatile` implement the main ABI behaviors.

## Control flow
Plugin startup calls `Initialize`, which registers `sysv-mips`; teardown unregisters via `Terminate`. `CreateInstance` checks the architecture and constructs `ABISysV_mips` with MC register info.

`PrepareTrivialCall` logs call details, writes up to four arguments into generic argument registers `r4`-`r7`, spills remaining arguments onto an 8-byte-aligned stack area starting at `sp + 16`, clears `zero`, writes `sp`, `ra`, `pc`, and writes the callee address into `r25` for PIC calls.

Return setting supports integer/enumeration and pointer values up to 64 bits using `r2` and optionally `r3`. Return extraction reads integer/pointer results from `r2`/`r3`, aggregates by treating `r2` as an address, and floating-point values from either integer registers under soft-float or `f0`/`f1` under hard-float.

Unwind plans model entry CFA as `r29 + 0` and previous PC in `r31`; the default plan marks unspecified registers undefined.

## Dependencies
Depends on LLDB core plugin, target, process, register, unwind, value object, status, and data extraction APIs. It uses LLVM `STLExtras` for `std::size` and `Triple` for architecture checks. It relies on `ArchSpec` MIPS FP flags to distinguish soft-float from hard-float behavior.

## Integration points
Integrated through `PluginManager::RegisterPlugin`, `RegInfoBasedABI`, generic LLDB register numbers, `Thread`/`RegisterContext`, `Process` memory writes, `ValueObjectConstResult`, `ValueObjectMemory`, and DWARF unwind plans. The MIPS CMake plugin target includes this file.

## Risks
`GetArgumentValues` is unimplemented. Return-value support excludes many complex, vector, and large scalar cases. Floating-point extraction uses raw pointer reinterpretation of integer data, making byte-order and host representation assumptions important. Stack-spill logic reserves based on total argument count rather than only spilled count, so changes need ABI review. Callee-save detection is string-based and must match register names exactly.

## Test/build signals
Build signal is inclusion in `lldbPluginABIMips`. Runtime test signals would include expression calls with 0-4 and more-than-4 arguments, PIC calls requiring `r25`, integer/pointer/float returns under soft and hard float, aggregate memory returns, and unwinding at function entry and with default MIPS frames.
