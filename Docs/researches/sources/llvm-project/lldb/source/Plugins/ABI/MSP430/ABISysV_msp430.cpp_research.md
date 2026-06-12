# Research: sources/llvm-project/lldb/source/Plugins/ABI/MSP430/ABISysV_msp430.cpp

## Purpose
Implements minimal LLDB SysV ABI support for MSP430 targets. It provides register metadata, unwind-plan defaults, callee-save/volatile classification, plugin creation, and lifecycle registration.

## Important APIs/data structures
The file defines an MSP430 DWARF register enum and `g_register_infos` table for 16-bit registers. `ABISysV_msp430` implements `GetRegisterInfoArray`, `GetRedZoneSize`, `CreateInstance`, `CreateFunctionEntryUnwindPlan`, `CreateDefaultUnwindPlan`, `RegisterIsVolatile`, `RegisterIsCalleeSaved`, `Initialize`, and `Terminate`.

## Control flow
`CreateInstance` accepts only `llvm::Triple::msp430`. Traditional trivial calls, argument extraction, return setting, and return extraction are stubs that return false, success-without-work, or null values. Function-entry unwind defines CFA as `sp + 2`, locates PC at CFA-2, and sets SP to the CFA. The default unwind is similar and marks FP unspecified.

## Dependencies
The implementation depends on LLDB plugin manager, unwind-plan, register-info, process/thread/value APIs, and LLVM triple parsing through the architecture check. Register-size logic assumes 2-byte MSP430 registers.

## Integration points
The plugin registers as `sysv-msp430` and is built by `lldbPluginABIMSP430`. Register metadata and unwind plans integrate with LLDB's generic register and fallback unwinding systems.

## Risks
The ABI is intentionally incomplete for expression calls and return values. `SetReturnValueObject` returns a default success status despite doing no writes, which could mislead callers. `RegisterIsCalleeSaved` assumes non-null `reg_info` and derives register number from byte offset.

## Test/build signals
Build coverage comes from `lldbPluginABIMSP430`. Runtime signals include ABI selection for MSP430 triples, 2-byte CFA validation, fallback unwind recovery of PC from stack, and register volatility for `r4` through `r10`.
