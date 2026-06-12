# Research: sources/llvm-project/compiler-rt/lib/fuzzer/FuzzerIO.h

## Purpose
This header declares libFuzzer's file, directory, path, output, and platform I/O abstraction layer. It provides common APIs while leaving filesystem primitives to platform-specific implementations.

## Important APIs and Data Structures
Important APIs include `FileToVector`, `FileToString`, `WriteToFile`, `AppendToFile`, `ReadDirToVectorOfUnits`, `GetSizedFilesFromDir`, `DirPlusFile`, `DirName`, `TmpDir`, `TempPath`, output helpers `Printf/Puts/VPrintf/RawPrint`, directory operations, file descriptor wrappers, and `getDevNull`. `SizedFile` stores a path and size and sorts by size.

## Control Flow
The header declares operations but does not implement them. The intended flow is that core fuzzer code reads corpora into `Unit` vectors, writes artifacts and feature files, recursively scans directories, and uses platform-specific primitives for filesystem mutations.

## Dependencies
It depends on `FuzzerDefs.h` for `Unit` and standard string/vector types. Implementations are split between `FuzzerIO.cpp` and platform files such as POSIX and Windows I/O sources.

## Integration Points
Almost every libFuzzer subsystem uses this API: driver corpus loading, fork temp directories, merge control files, data-flow trace collection, artifact writing, crash minimization, logging, and sanitizer report redirection.

## Risks
Callers must distinguish functions that exit on errors from those that return empty data. Recursive directory operations can be expensive on large corpora. Path composition is intentionally simple and relies on `GetSeparator`, so callers should avoid passing ambiguous empty paths.

## Test and Build Signals
Signals include platform-specific I/O builds, corpus directory scans returning expected files, artifact writes succeeding, stdout/stderr redirection working under `close_fd_mask`, and recursive create/remove behavior passing on POSIX and Windows.
