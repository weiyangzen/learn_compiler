# Research: sources/llvm-project/lldb/source/Plugins/Process/minidump/RegisterContextMinidump_x86_64.h

## Purpose
Declares 64-bit x86_64 minidump CONTEXT structures, context flag masks, and the converter into LLDB's POSIX x86_64 register layout.

## Important APIs/data structures
- `ConvertMinidumpContext_x86_64` converts raw CONTEXT bytes to a target register-interface layout.
- `Uint128`, `MinidumpXMMSaveArea32AMD64`, and `MinidumpContext_x86_64` model Windows/Breakpad x86_64 register state, including GPRs, segment registers, debug registers, vector state, and LLDB-specific FS/GS base fields.
- `MinidumpContext_x86_64_Flags` describes valid context groups, including `LLDBSpecific`.

## Control flow
The implementation reads this fixed-layout structure and conditionally copies supported groups into the destination GPR buffer according to flags.

## Dependencies
Depends on `MinidumpTypes.h`, LLDB `RegisterContext`, Process Utility register interfaces and x86 enums, LLVM endian wrappers, ArrayRef, and bitmask enum support.

## Integration points
Used by `ThreadMinidump` for `llvm::Triple::x86_64` minidumps. Its output enables reuse of `RegisterContextCorePOSIX_x86`.

## Risks
Struct layout and endian fields must match producer output exactly. The union/vector fields are declared for layout completeness but not converted by the current implementation. LLDB-specific fields require producers and consumers to agree on extended layout.

## Test/build signals
Compilation through the minidump plugin; x86_64 register fixture tests should verify conversion offsets and flag handling.
