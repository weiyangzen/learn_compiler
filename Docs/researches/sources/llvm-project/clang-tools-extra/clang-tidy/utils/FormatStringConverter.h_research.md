# Research: sources/llvm-project/clang-tools-extra/clang-tidy/utils/FormatStringConverter.h

## Purpose
`FormatStringConverter.h` declares the converter used by clang-tidy checks to rewrite printf-style format calls into standard C++ formatting calls.

## Important APIs/data structures
- `FormatStringConverter` implements `FormatStringHandler`.
- `Configuration` controls strict integer compatibility and optional trailing newline removal.
- `canApply()`, `conversionNotPossibleReason()`, `applyFixes()`, and `usePrintNewlineFunction()` are the main public methods.
- Private state tracks call arguments, the original and converted format strings, argument casts, `c_str()` removals, and width/precision rotations.

## Control flow
The constructor performs parsing and populates conversion state. Callers then query whether conversion succeeded and ask `applyFixes()` to attach all required fix-its to a diagnostic.

## Dependencies
The header exposes Clang AST, format-string, matcher, diagnostic, source manager, preprocessor, and language option types. The implementation lives in `FormatStringConverter.cpp`.

## Integration points
It is designed as a utility for modernization checks that recognize printf-family calls. Those checks provide the `CallExpr`, format-argument offset, `ASTContext`, `SourceManager`, `Preprocessor`, and conversion policy.

## Risks
Because the class owns state derived from a specific `CallExpr`, it should be used per candidate call. Callers must respect `canApply()` before emitting fixes and must account for the converter choosing a newline-printing API.

## Test/build signals
Compilation validates the interface with Clang format parser callbacks. Behavioral tests should inspect both the rewritten string and accompanying argument edits.
