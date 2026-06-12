# Research: sources/llvm-project/clang-tools-extra/clang-tidy/readability/RedundantPreprocessorCheck.h

## Purpose
Declares the preprocessor-based check for redundant nested conditional directives.

## Important APIs/Data Structures
`RedundantPreprocessorCheck` derives from `ClangTidyCheck` and overrides `registerPPCallbacks`. It has no custom options or AST matcher callbacks.

## Control Flow
During preprocessor setup, the implementation installs `PPCallbacks` that inspect `#if`, `#ifdef`, `#ifndef`, and `#endif` events.

## Dependencies
Includes the clang-tidy base check header and references `SourceManager` and `Preprocessor` through the virtual callback signature.

## Integration Points
Registered as `readability-redundant-preprocessor`.

## Risks
Because it operates before AST construction, behavior depends on preprocessor callback ordering and source-location handling.

## Test/Build Signals
Compile validates the callback signature. Tests should be preprocessor-oriented rather than AST-only.
