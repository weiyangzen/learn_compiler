# Research: sources/llvm-project/lldb/source/Plugins/Process/gdb-remote/GDBRemoteRegisterFallback.cpp

## Purpose

`GDBRemoteRegisterFallback.cpp` provides fallback dynamic register definitions for remote stubs that do not supply complete register metadata. It creates basic general-purpose register lists for a small set of architectures so LLDB can still perform minimal register access.

## Important APIs and Data Structures

The implementation defines local macros `REG`, `R64`, `R32`, and `R16` to construct `DynamicRegisterInfo::Register` entries with names, sizes, unsigned integer encoding, hex formatting, invalid register-number metadata, and empty relationships. Architecture-specific helpers return vectors for AArch64, MSP430, x86, and x86_64.

`GetFallbackRegisters(const ArchSpec &arch_to_use)` is the exported function. It switches on `arch_to_use.GetMachine()` and returns the corresponding vector or an empty vector for unsupported architectures.

## Control flow

The control flow is simple: caller passes an `ArchSpec`, the function checks the LLVM triple machine kind, and the selected helper constructs a vector of register descriptors. The helpers set a single register set name, `"general purpose registers"`, and list architecture-specific register names and byte sizes. Unsupported machines fall through to an empty result.

## Dependencies

The file depends on `GDBRemoteRegisterFallback.h`, `DynamicRegisterInfo::Register`, `ConstString`, LLDB register constants such as `LLDB_INVALID_INDEX32` and `LLDB_INVALID_REGNUM`, LLDB encoding/format enums, and LLVM triple machine identifiers exposed through `ArchSpec`.

## Integration points

This fallback is used by gdb-remote register discovery code when target XML or `qRegisterInfo` data is unavailable or insufficient. The returned register vectors can seed `DynamicRegisterInfo` so `GDBRemoteRegisterContext` has names, sizes, and register-set grouping for basic operations.

## Risks

The fallback definitions are intentionally minimal. They omit DWARF, generic, ehframe, and process-plugin register numbers, and they do not encode invalidate/value relationships. That means they are useful for basic display/access but may be insufficient for unwinding, expression evaluation, or advanced architecture features. Register ordering must match the remote stub's implicit packet layout; if it does not, reads and writes can target the wrong bytes.

## Test/Build Signals

Build signals include successful macro expansion into `DynamicRegisterInfo::Register` constructors for all supported architectures. Tests should verify that AArch64, MSP430, x86, and x86_64 return non-empty expected register name/size lists, while unsupported architectures return an empty vector. Integration tests should cover operation against a stub that lacks register metadata.
