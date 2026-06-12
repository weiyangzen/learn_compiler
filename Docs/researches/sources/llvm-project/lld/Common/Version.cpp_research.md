# Research: sources/llvm-project/lld/Common/Version.cpp

## Purpose
This file implements lld version string construction. It combines optional vendor branding, the configured LLD version string, and optional repository/revision data generated at build time.

## Important APIs/Data Structures
`lld::getLLDVersion` returns a `std::string`. It uses `LLD_VENDOR`, `LLD_VERSION_STRING`, and the generated `LLVM_REPOSITORY`/`LLVM_REVISION` macros from `VCSVersion.inc` when available. `LLVM_REVISION` support comes through LLVM's VCS revision header.

## Control Flow
At runtime, callers request the version string. Preprocessor branches decide whether to prepend vendor text and whether to append repository/revision information in parentheses.

## Dependencies
The file depends on `lld/Common/Version.h`, generated `VCSVersion.inc`, and LLVM VCS revision support. The generated header is produced by the Common CMake file.

## Integration Points
All lld drivers use this helper for `--version` or equivalent output. Build configuration controls whether VCS data is present.

## Risks
Stale or missing generated VCS headers produce less informative version strings. Vendor macro formatting affects user-visible output. The function has no runtime validation of repository/revision consistency.

## Test/Build Signals
Build tests should verify `VCSVersion.inc` generation and successful inclusion. Driver tests should cover version output with and without forced VCS/vendor metadata.
