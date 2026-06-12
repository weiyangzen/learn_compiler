# Research: sources/llvm-project/lldb/source/Plugins/ObjectFile/PECOFF/WindowsMiniDump.cpp

## Purpose
`WindowsMiniDump.cpp` implements Windows-specific minidump core saving for the PE/COFF plugin while keeping WinAPI macro exposure out of `ObjectFilePECOFF.cpp`.

## Important APIs and Data Structures
The single public function is `lldb_private::SaveMiniDump`. On `_WIN32`, it uses WinAPI handles, `OpenProcess`, `CreateFileW`, `MiniDumpWriteDump`, `CloseHandle`, and `MiniDumpWithFullMemoryInfo`. It converts LLDB's output `FileSpec` path from UTF-8 to a wide string with `llvm::ConvertUTF8toWide`.

## Control flow
The function validates `process_sp`, then on Windows retrieves the output file, opens the target process for query and VM read, converts the output path, creates the destination file, calls `MiniDumpWriteDump`, closes handles, and converts Win32 failure codes to LLDB `Status`. On non-Windows builds it returns false.

## Dependencies
The file depends on `WindowsMiniDump.h`, LLDB `FileSpec`, LLVM UTF conversion, and, under `_WIN32`, LLDB's Windows host header plus `dbghelp.h`. The PE/COFF CMake file links `dbghelp` on Windows.

## Integration points
`ObjectFilePECOFF::SaveCore` delegates directly to this function. The separation also prevents Windows macro collisions in the larger PE/COFF reader implementation.

## Risks
The Windows path assumes `SaveCoreOptions::GetOutputFile` has a value; callers are expected to validate this. Handle creation failures before `MiniDumpWriteDump` are not all separately checked before later use. Non-Windows callers get a simple false result. UTF conversion failure returns a generic status.

## Test/Build Signals
Windows build tests should confirm linkage with DbgHelp and successful minidump creation for a live process. Negative tests should cover invalid output paths, denied process access, UTF conversion failure, and non-Windows behavior returning false.
