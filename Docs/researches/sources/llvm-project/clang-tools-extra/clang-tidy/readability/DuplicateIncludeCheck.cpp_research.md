# Research: sources/llvm-project/clang-tools-extra/clang-tidy/readability/DuplicateIncludeCheck.cpp

## Purpose
This implementation tracks include directives in a file and reports repeated includes. It belongs to the `readability` clang-tidy area and participates in the normal ClangTidyCheck matcher/diagnostic lifecycle. The file is 147 lines long in this checkout.

## Important APIs/data structures
- includes `"DuplicateIncludeCheck.h"`, `"../utils/OptionsUtils.h"`, `"clang/Frontend/CompilerInstance.h"`, `"clang/Lex/Preprocessor.h"`, `"llvm/ADT/STLExtras.h"`, `"llvm/ADT/SmallVector.h"`, `"llvm/Support/Regex.h"`, `<memory>`
- declares `class DuplicateIncludeCallbacks : public PPCallbacks`
- defines methods: `DuplicateIncludeCallbacks::FileChanged`, `DuplicateIncludeCallbacks::InclusionDirective`, `FixItHint::CreateRemoval`, `DuplicateIncludeCallbacks::MacroDefined`, `DuplicateIncludeCallbacks::MacroUndefined`, `DuplicateIncludeCheck::registerPPCallbacks`, `DuplicateIncludeCheck::storeOptions`, `DuplicateIncludeCheck::DuplicateIncludeCheck`, `DuplicateIncludeCallbacks::DuplicateIncludeCallbacks`
- stores state/configuration fields: `llvm::ArrayRef<StringRef> IgnoredList);`; `SmallVector<FileList> Files;`; `SmallVector<llvm::Regex> AllowedRegexes;`
- uses clang-tidy options: `Options.get("IgnoredFilesList", ""))) {}`; `Options.store(Opts, "IgnoredFilesList",`
- diagnostic: "duplicate include"

## Control flow
- hooks preprocessor callbacks through `registerPPCallbacks` for include/directive-level analysis.
- persists configurable options so `.clang-tidy` settings round-trip through clang-tidy configuration.

## Dependencies
- source-level include dependency `"DuplicateIncludeCheck.h"`
- source-level include dependency `"../utils/OptionsUtils.h"`
- source-level include dependency `"clang/Frontend/CompilerInstance.h"`
- source-level include dependency `"clang/Lex/Preprocessor.h"`
- source-level include dependency `"llvm/ADT/STLExtras.h"`
- source-level include dependency `"llvm/ADT/SmallVector.h"`
- source-level include dependency `"llvm/Support/Regex.h"`
- source-level include dependency `<memory>`
- depends on lexer/source-manager utilities for precise source ranges and fix-it text.
- uses clang-tidy utility helpers from the local tooling support libraries.
- depends on preprocessor callback APIs instead of only AST traversal.

## Integration points
- paired header declares `DuplicateIncludeCheck` for module registration and external construction by clang-tidy factories.
- integrates with preprocessing before semantic AST checks by observing includes or pragmas directly.

## Risks
- fix-it correctness depends on valid source ranges, spelling locations, and macro handling; bad ranges can produce invalid edits.
- macro expansions require conservative handling to avoid diagnostics or fixes at misleading locations.

## Test/build signals
- this research was limited to `sources/llvm-project/clang-tools-extra/clang-tidy/readability/DuplicateIncludeCheck.cpp` and did not inspect external tests or unlisted project files.
- implementation build signal is compile/link success through its module target plus clang-tidy runtime behavior when the registered check is enabled.
- diagnostic strings and fix-it paths should be covered by clang-tidy style regression tests, though those tests are outside the listed source set.
- option parsing should be tested with default and configured `.clang-tidy` values.
