# Research: sources/llvm-project/compiler-rt/lib/fuzzer/FuzzerIOWindows.cpp

## Purpose
Implements libFuzzer filesystem and descriptor helpers for Windows. It mirrors the POSIX `FuzzerIO` surface while handling Win32 attributes, handles, path separators, drive/UNC path parsing, temporary directories, and `NUL` output.

## Important APIs and Data Structures
Exports `IsFile`, `IsDirectory`, `FileSize`, `Basename`, `DirName`, `TmpDir`, recursive listing/iteration, descriptor wrappers, `RemoveFile`, `RenameFile`, `GetHandleFromFd`, `IsSeparator`, `MkDir`, `RmDir`, `RawPrint`, and `getDevNull`. Private parsing helpers include `ParseDrive`, `ParseDir`, `ParseServerAndShare`, `ParseLocation`, and `ParseFileName`.

## Control Flow
Directory scans use `FindFirstFileA`/`FindNextFileA`, skip `.` and `..`, recurse through directories, and push files after attribute/type checks. `DirName` parses path location, directory components, and filename to preserve Windows drive, UNC, and extended path forms.

## Dependencies
Compiled only for `LIBFUZZER_WINDOWS`. Depends on `FuzzerPlatform.h`, `FuzzerExtFunctions.h`, `FuzzerIO.h`, CRT `_fdopen`/`_dup`/`_unlink`, and Win32 APIs.

## Integration Points
Supplies Windows behavior for corpus traversal, artifact paths, coverage filters, merge control files, and command-output suppression.

## Risks
Path parsing is custom and must preserve edge cases such as `C:`, `\\server\share\`, and `\\?\` paths. Some Win32 failures print and continue while others exit, so callers inherit mixed error semantics.

## Test and Build Signals
Build coverage requires Windows compiler-rt targets. Tests should cover recursive corpus discovery, `DirName` edge cases, and `NUL` output handling.
