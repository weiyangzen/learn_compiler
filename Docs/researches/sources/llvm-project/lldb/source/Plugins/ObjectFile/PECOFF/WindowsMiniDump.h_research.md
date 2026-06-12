# Research: sources/llvm-project/lldb/source/Plugins/ObjectFile/PECOFF/WindowsMiniDump.h

## Purpose
This header declares the PE/COFF plugin's Windows minidump saving helper. It isolates the save-core API from WinAPI implementation details.

## Important APIs and Data Structures
The sole API is `lldb_private::SaveMiniDump(const lldb::ProcessSP &, SaveCoreOptions &, Status &)`, declared inside `lldb_private`. It takes the process to dump, mutable core-save options, and an output status.

## Control flow
`ObjectFilePECOFF::SaveCore` calls this helper after plugin-manager validation. The implementation conditionally performs WinAPI minidump writing or returns false on unsupported hosts.

## Dependencies
The header includes `lldb/Target/Process.h`, which provides `ProcessSP` and related declarations. `SaveCoreOptions` and `Status` are referenced through included LLDB target/forward declarations available from that header set.

## Integration points
This is the narrow interface between the PE/COFF object-file plugin and Windows DbgHelp-based core writing. It is built into `lldbPluginObjectFilePECOFF`.

## Risks
The header does not expose host capability; callers must interpret a false return and status. Because the function mutates or reads `SaveCoreOptions`, future changes to save-style handling need coordination with `ObjectFilePECOFF::SaveCore`.

## Test/Build Signals
Compile-time signals include successful declaration use from `ObjectFilePECOFF.cpp` and definition linkage from `WindowsMiniDump.cpp`. Runtime signals are save-core success on Windows and clean false return on non-Windows.
