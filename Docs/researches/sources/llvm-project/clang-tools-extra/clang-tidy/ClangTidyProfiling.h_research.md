# Research: sources/llvm-project/clang-tools-extra/clang-tidy/ClangTidyProfiling.h

## Purpose
`ClangTidyProfiling.h` declares the profiling object used to report clang-tidy check timings.

## Important APIs/Data Structures
Key APIs are `ClangTidyProfiling::StorageParams` with `Timestamp`, `SourceFilename`, and `StoreFilename`; private output helpers; public `Records` as `llvm::StringMap<llvm::TimeRecord>`; and constructors/destructor.

## Control Flow
A caller optionally constructs `StorageParams` from a profile prefix and source file, passes the object to MatchFinder profiling, and lets destruction emit or store collected timings.

## Dependencies
The header depends on LLVM `StringMap`, chrono, timers, optional strings, and forward-declared raw streams.

## Integration Points
It is integrated through `ClangTidyContext::getProfileStorageParams()` and `ClangTidyASTConsumerFactory` profiling setup.

## Risks
The API relies on destruction for output and has mutable public records, so users must preserve object lifetime until profiling producers are done.

## Test/Build Signals
Build signals are successful use with `MatchFinderOptions::CheckProfiling`. Runtime signals are populated timing records and output in table or JSON form.

