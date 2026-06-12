# Research: sources/llvm-project/clang-tools-extra/clang-tidy/readability/UseStdMinMaxCheck.h

## Purpose
Declares the clang-tidy readability check that replaces certain conditional assignments with equivalent `std::min` or `std::max` calls.

## Important APIs/Data Structures
Defines `clang::tidy::readability::UseStdMinMaxCheck`, derived from `ClangTidyCheck`. It overrides language support, preprocessor callback registration, option storage, matcher registration, match checking, and traversal kind. The only data member is `utils::IncludeInserter IncludeInserter`.

## Control Flow
The class is constructed by clang-tidy's check factory. It reports support only for C++ language modes, registers matchers and preprocessor callbacks during check setup, and then handles AST matches through `check()`. `getCheckTraversalKind()` requests `TK_IgnoreUnlessSpelledInSource` to avoid implicit AST nodes.

## Dependencies
Includes `../ClangTidyCheck.h` for the check base and `../utils/IncludeInserter.h` for header insertion state. It references Clang `LangOptions`, `SourceManager`, `Preprocessor`, and AST matcher types through the overridden interface.

## Integration Points
The header is consumed by the implementation file and by the readability tidy module that registers the check. The option surface includes `IncludeStyle`, persisted through the implementation's `storeOptions`.

## Risks
The check is intentionally C++ only because the replacement uses `std::min`/`std::max`. Traversal-kind choice affects which template/implicit nodes can be observed; changing it could create duplicate or unsafe diagnostics.

## Test/Build Signals
Compilation validates interface compatibility with `ClangTidyCheck`. Functional signals should come from clang-tidy readability tests that instantiate the check and verify diagnostics/fix-its.
