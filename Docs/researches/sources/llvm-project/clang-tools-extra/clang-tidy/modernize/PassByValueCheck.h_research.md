# Research: sources/llvm-project/clang-tools-extra/clang-tidy/modernize/PassByValueCheck.h

## Purpose
Declares the `PassByValueCheck` clang-tidy check class.

## Important APIs/Data Structures
The class derives from `ClangTidyCheck` and overrides language gating, option storage, preprocessor callback registration, matcher registration, and `check`. Private state is `utils::IncludeInserter Inserter`, `ValuesOnly`, and `IgnoreMacros`.

## Control Flow
The header establishes the lifecycle: construct with options, register the preprocessor for include insertion, register matchers, then process matches.

## Dependencies
Includes `../ClangTidyCheck.h` and `../utils/IncludeInserter.h`. Forward-declared clang-tidy callback types are provided by those headers.

## Integration Points
The module registry instantiates this class for `modernize-pass-by-value`. `isLanguageVersionSupported` limits it to C++ because the implementation relies on constructors, references, and move semantics.

## Risks
Option names and member types must stay synchronized with the implementation. Since booleans are const, options are fixed at construction time.

## Test/Build Signals
Header-level build signals are override signature compatibility and availability of include insertion types. Configuration tests should confirm the declared options are persisted by `storeOptions`.
