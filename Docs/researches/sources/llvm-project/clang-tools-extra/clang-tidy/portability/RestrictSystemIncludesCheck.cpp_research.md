# Research: sources/llvm-project/clang-tools-extra/clang-tidy/portability/RestrictSystemIncludesCheck.cpp

## Purpose
This implementation enforces an allow-list for system headers and reports disallowed inclusions. It belongs to the `portability` clang-tidy area and participates in the normal ClangTidyCheck matcher/diagnostic lifecycle. The file is 77 lines long in this checkout.

## Important APIs/data structures
- includes `"RestrictSystemIncludesCheck.h"`, `"clang/Frontend/CompilerInstance.h"`, `"clang/Lex/HeaderSearch.h"`, `"clang/Lex/PPCallbacks.h"`, `"clang/Lex/Preprocessor.h"`, `"llvm/ADT/DenseMap.h"`, `"llvm/ADT/SmallVector.h"`, `"llvm/Support/Path.h"`, and 1 more
- defines methods: `RestrictedIncludesPPCallbacks::InclusionDirective`, `RestrictedIncludesPPCallbacks::EndOfMainFile`, `RestrictSystemIncludesCheck::registerPPCallbacks`, `RestrictSystemIncludesCheck::storeOptions`, `std::strcspn`
- uses clang-tidy options: `Options.store(Opts, "Includes", AllowedIncludes)`
- diagnostic: "system include %0 not allowed, transitively included from %1"
- diagnostic: "system include %0 not allowed"

## Control flow
- hooks preprocessor callbacks through `registerPPCallbacks` for include/directive-level analysis.
- persists configurable options so `.clang-tidy` settings round-trip through clang-tidy configuration.

## Dependencies
- source-level include dependency `"RestrictSystemIncludesCheck.h"`
- source-level include dependency `"clang/Frontend/CompilerInstance.h"`
- source-level include dependency `"clang/Lex/HeaderSearch.h"`
- source-level include dependency `"clang/Lex/PPCallbacks.h"`
- source-level include dependency `"clang/Lex/Preprocessor.h"`
- source-level include dependency `"llvm/ADT/DenseMap.h"`
- source-level include dependency `"llvm/ADT/SmallVector.h"`
- source-level include dependency `"llvm/Support/Path.h"`
- source-level include dependency `<cstring>`
- depends on lexer/source-manager utilities for precise source ranges and fix-it text.
- depends on preprocessor callback APIs instead of only AST traversal.

## Integration points
- paired header declares `RestrictSystemIncludesCheck` for module registration and external construction by clang-tidy factories.
- integrates with preprocessing before semantic AST checks by observing includes or pragmas directly.

## Risks
- fix-it correctness depends on valid source ranges, spelling locations, and macro handling; bad ranges can produce invalid edits.

## Test/build signals
- this research was limited to `sources/llvm-project/clang-tools-extra/clang-tidy/portability/RestrictSystemIncludesCheck.cpp` and did not inspect external tests or unlisted project files.
- implementation build signal is compile/link success through its module target plus clang-tidy runtime behavior when the registered check is enabled.
- diagnostic strings and fix-it paths should be covered by clang-tidy style regression tests, though those tests are outside the listed source set.
- option parsing should be tested with default and configured `.clang-tidy` values.
