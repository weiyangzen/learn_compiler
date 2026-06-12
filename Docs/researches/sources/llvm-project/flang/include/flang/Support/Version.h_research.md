# Research: sources/llvm-project/flang/include/flang/Support/Version.h

## Purpose
Declares utilities for retrieving Flang and LLVM repository/version strings used in compiler banners and diagnostics.

## Important APIs/Data Structures
APIs include `getFlangRepositoryPath`, `getLLVMRepositoryPath`, `getFlangRevision`, `getLLVMRevision`, `getFlangFullRepositoryVersion`, `getFlangFullVersion`, and `getFlangToolFullVersion(llvm::StringRef ToolName)`.

## Control Flow
No implementation appears here. Implementations combine generated values from `flang/Version.inc` with repository path/revision/vendor information.

## Dependencies
Depends on generated `flang/Version.inc` and `llvm::StringRef`.

## Integration Points
Used by Flang driver tools and any component printing version information or embedding compiler provenance.

## Risks
Generated include availability is required during configured builds. Repository information can differ when Flang and LLVM come from separate repositories, which these APIs explicitly account for.

## Test/Build Signals
Build systems must generate `Version.inc`. Driver/version tests should verify full version strings and custom tool names.
