# Research: sources/llvm-project/lldb/source/Plugins/ABI/PowerPC/ABISysV_ppc64.h

## Purpose
Declares the 64-bit PowerPC System V ABI plugin class for LLDB. It defines the ABI hook surface and endian-aware private support needed by the implementation.

## Important APIs/data structures
- `class ABISysV_ppc64 : public lldb_private::RegInfoBasedABI`.
- Public overrides include call preparation, argument retrieval, return handling, unwind creation, volatility, CFA/PC validation, red-zone size, and register info access.
- `GetPluginNameStatic` returns `sysv-ppc64`.
- Private `GetByteOrder` supports endian-specific register metadata and stack layout decisions.

## Control flow
LLDB obtains instances through `CreateInstance`. Virtual methods are called by expression evaluation, injected calls, return-value materialization, and unwinding. `CallFrameAddressIsValid` rejects zero and non-8-byte-aligned CFAs. `CodeAddressIsValid` accepts any address.

## Dependencies
Includes `lldb/Target/ABI.h`, `lldb/lldb-forward.h`, and `lldb/lldb-private.h`. The declarations depend on LLDB types for threads, values, status, stack frames, compiler types, unwind plans, register info, process handles, and architecture specs.

## Integration points
Implemented by `ABISysV_ppc64.cpp`, compiled into `lldbPluginABIPowerPC`, and initialized by the PowerPC family coordinator. The private byte-order hook connects the ABI object to process-level endian state.

## Risks
The header intentionally relaxes the ABI's 16-byte stack alignment to 8 bytes for trap unwinding. `CodeAddressIsValid` performs no filtering, so downstream code must tolerate invalid PCs. Any changes to `GetByteOrder` behavior can affect register-table selection, call-frame layout, and return extraction.

## Test/build signals
Compile-time signals are override compatibility and successful inclusion in the PowerPC plugin. Runtime signals should cover PPC64 plugin creation, big/little endian paths, relaxed CFA validation, broad PC acceptance, and all call/return/unwind hook dispatch.
