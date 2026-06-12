# Research: sources/llvm-project/lldb/source/Plugins/Process/gdb-remote/GDBRemoteRegisterFallback.h

## Purpose

`GDBRemoteRegisterFallback.h` declares the fallback register-definition provider for the gdb-remote process plugin. It gives callers a single API for obtaining architecture-specific default register lists when the remote target does not describe registers itself.

## Important APIs and Data Structures

The only declared API is `GetFallbackRegisters(const ArchSpec &arch_to_use)`, returning `std::vector<DynamicRegisterInfo::Register>`. The return type is the same register descriptor type used by LLDB dynamic register metadata.

## Control flow

This header contains no runtime control flow. The implementation chooses the returned vector based on the `ArchSpec` machine kind.

## Dependencies

The header includes `<vector>`, `lldb/Target/DynamicRegisterInfo.h`, and `lldb/Utility/ArchSpec.h`. It lives in `lldb_private::process_gdb_remote`, matching the rest of the gdb-remote process plugin.

## Integration points

Register discovery and initialization code can include this header to request fallback register descriptors before constructing or updating `GDBRemoteDynamicRegisterInfo`. The resulting metadata feeds register context operations in `GDBRemoteRegisterContext`.

## Risks

Because the API returns fallback metadata rather than authoritative target metadata, callers must prefer remote-provided register descriptions when available. The function can return an empty vector, so callers need an unsupported-architecture path. Any change to `DynamicRegisterInfo::Register` construction requirements must be reflected in the implementation.

## Test/Build Signals

Build signals include successful inclusion wherever `ArchSpec` and `DynamicRegisterInfo` are available. Tests should check that callers handle both populated and empty vectors and that fallback metadata can be accepted by dynamic register info setup code without assertion failures.
