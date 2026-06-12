# Research: sources/llvm-project/compiler-rt/lib/fuzzer/FuzzerIO.cpp

## Purpose
This file implements the platform-neutral portion of libFuzzer's I/O utilities: reading and writing files, corpus directory loading, output routing, recursive directory creation/removal wrappers, and temporary path construction.

## Important APIs and Data Structures
Implemented functions include `GetOutputFile`, `SetOutputFile`, `GetEpoch`, `FileToVector`, `FileToString`, `CopyFileToErr`, `WriteToFile`, `AppendToFile`, `ReadDirToVectorOfUnits`, `GetSizedFilesFromDir`, `DirPlusFile`, `DupAndCloseStderr`, `CloseStdout`, `Puts`, `Printf`, `VPrintf`, `MkDirRecursive`, `RmDirRecursive`, and `TempPath`. A static `FILE *OutputFile` defaults to `stderr`.

## Control Flow
Reads use binary `ifstream`, optionally exiting on missing input. Directory loading asks platform code for recursive file lists, filters by epoch when requested, prints progress at powers of two after 1024 files, and appends nonempty files. Writes use C `FILE *` APIs so artifact writes remain usable from signal-handler contexts. Recursive mkdir walks up to an existing parent before creating leaves.

## Dependencies
It depends on `FuzzerDefs.h`, `FuzzerExtFunctions.h`, `FuzzerIO.h`, `FuzzerUtil.h`, C varargs, file streams, iterators, and `stat`. It delegates platform-specific operations such as `ListFilesInDirRecursive`, `DuplicateFile`, `DiscardOutput`, `OpenFile`, `MkDir`, `RmDir`, and `RemoveFile`.

## Integration Points
Driver, fork mode, merge, data-flow trace, corpus management, and artifact saving all rely on these functions. `DupAndCloseStderr` also integrates with sanitizer reporting by calling `EF->__sanitizer_set_report_fd` when available.

## Risks
`FileToVector` reports a missing file as "No such directory", which can be imprecise but is existing behavior. `WriteToFile` and `AppendToFile` silently return on `fopen` failure, so callers needing hard failure must validate separately. `MkDirRecursiveInner` has only minimal recursion protection for `"."` and depends on `DirName` behavior for roots.

## Test and Build Signals
Signals include successful corpus loading, stable progress output for large directories, artifacts and logs written at expected paths, stderr redirection preserving sanitizer report output, recursive directory creation/removal working across platforms, and no crashes when optional output files cannot be opened.
