# Research: sources/llvm-project/clang-tools-extra/clang-tidy/readability/IdentifierLengthCheck.h

## Purpose
Declares `IdentifierLengthCheck`, a clang-tidy readability check for identifiers whose names are too short.

## Important APIs/Data Structures
The class derives from `ClangTidyCheck` and stores minimum length options, raw ignored regex strings, compiled `llvm::Regex` objects, and `LineCountThreshold`.

## Control Flow
Options are loaded during construction and serialized by `storeOptions`. The implementation registers matchers and performs category-specific checks based on these stored values.

## Dependencies
Depends on clang-tidy base APIs and LLVM regex support.

## Integration Points
The raw string and compiled regex pairs let options round-trip while still enabling efficient matching in `check`.

## Risks
Invalid or overly broad regexes can affect behavior globally for a category. Because compiled regexes are member state, constructor option parsing is the point where configuration validity matters.

## Test/Build Signals
Build validates clang-tidy override signatures. Option tests should confirm regex values are stored unchanged and all category-specific thresholds are respected.
