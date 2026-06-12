# Research: sources/llvm-project/clang-tools-extra/clang-tidy/portability/AvoidPragmaOnceCheck.cpp

## Purpose
This implementation detects #pragma once in headers for projects that prefer conventional include guards. It belongs to the `portability` clang-tidy area and participates in the normal ClangTidyCheck matcher/diagnostic lifecycle. The file is 51 lines long in this checkout.

## Important APIs/data structures
- includes `"AvoidPragmaOnceCheck.h"`, `"clang/Basic/SourceManager.h"`, `"clang/Lex/PPCallbacks.h"`, `"clang/Lex/Preprocessor.h"`, `"llvm/ADT/StringRef.h"`
- declares `class PragmaOnceCallbacks : public PPCallbacks`
- defines methods: `AvoidPragmaOnceCheck::registerPPCallbacks`

## Control flow
- hooks preprocessor callbacks through `registerPPCallbacks` for include/directive-level analysis.

## Dependencies
- source-level include dependency `"AvoidPragmaOnceCheck.h"`
- source-level include dependency `"clang/Basic/SourceManager.h"`
- source-level include dependency `"clang/Lex/PPCallbacks.h"`
- source-level include dependency `"clang/Lex/Preprocessor.h"`
- source-level include dependency `"llvm/ADT/StringRef.h"`
- depends on lexer/source-manager utilities for precise source ranges and fix-it text.
- depends on preprocessor callback APIs instead of only AST traversal.

## Integration points
- paired header declares `AvoidPragmaOnceCheck` for module registration and external construction by clang-tidy factories.
- integrates with preprocessing before semantic AST checks by observing includes or pragmas directly.

## Risks
- main risk is drift between the declaration/build glue and the paired implementation or module registration.

## Test/build signals
- this research was limited to `sources/llvm-project/clang-tools-extra/clang-tidy/portability/AvoidPragmaOnceCheck.cpp` and did not inspect external tests or unlisted project files.
- implementation build signal is compile/link success through its module target plus clang-tidy runtime behavior when the registered check is enabled.
- diagnostic strings and fix-it paths should be covered by clang-tidy style regression tests, though those tests are outside the listed source set.
