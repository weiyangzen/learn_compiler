# Research: sources/llvm-project/clang-tools-extra/clang-tidy/llvm/IncludeOrderCheck.cpp

## Purpose
Implements LLVM include ordering diagnostics and fix-its using preprocessor include callbacks.

## Important APIs/Data Structures
Important data structures are `IncludeOrderPPCallbacks`, `IncludeDirective`, `FileIncludes`, `IncludeDirectives`, and `getPriority`. Includes are bucketed per `FileID`, marked for main-module header status, grouped into contiguous blocks, and sorted by priority plus filename.

## Control Flow
`registerPPCallbacks` installs the callback object. `InclusionDirective` records each include and marks the first non-angled include as the main module. `EndOfMainFile` forms blocks separated by non-adjacent line numbers, sorts indices within each block, emits one diagnostic per unsorted block, and creates replacement fix-its for the include filename lines that need reordering. State is cleared afterward.

## Dependencies
Depends on Clang preprocessor callbacks, `SourceManager`, `CharSourceRange`, `Token`, and LLVM `sort`/STL helpers.

## Integration Points
Registered as `llvm-include-order`. It integrates with preprocessing rather than AST matching, so it sees textual include order before semantic analysis.

## Risks
The block heuristic avoids sorting across blank lines or preprocessor directives but may mishandle comments associated with includes, as noted by the FIXME. It currently does not diagnose duplicates. Main-module detection is simply the first non-angled include.

## Test/Build Signals
Build signal is inclusion in the LLVM module. Tests should verify priority buckets, contiguous-block behavior, main-module preservation, gtest/gmock ordering, system includes, fix-it ranges, and duplicate include non-handling.
