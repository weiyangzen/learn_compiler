# Research: sources/llvm-project/lldb/source/Plugins/Process/minidump/NtStructures.h

## Purpose
Defines the Windows 64-bit Thread Environment Block layout needed for WOW64 minidump context recovery.

## Important APIs/data structures
- `TEB64` models enough of the 64-bit TEB to expose `process_environment_block`, `tls_slots[64]`, and `tls_expansion_slots` at the expected offsets.
- Fields use LLVM little-endian integer wrappers to match minidump data.

## Control flow
`MinidumpParser::GetThreadContextWow64` reads a `TEB64` from captured memory at a thread's environment block address, then uses TLS slot 1 to locate the 32-bit guest CONTEXT.

## Dependencies
Depends only on `llvm/Support/Endian.h` and the minidump namespace. It intentionally models a binary layout rather than behavior.

## Integration points
This header is included by `MinidumpParser.cpp` for WOW64 support. It is part of the path that lets LLDB debug a 32-bit Windows process captured by a 64-bit dumper.

## Risks
The layout is partial and version-sensitive; if Windows TEB offsets differ for a captured process, WOW64 context extraction can fail or read the wrong address. There are nested include guards with different names, so edits should preserve effective guarding.

## Test/build signals
Compilation validates the type. Behavioral tests require a WOW64 minidump where the 64-bit TEB and TLS slot point to a valid 32-bit context.
