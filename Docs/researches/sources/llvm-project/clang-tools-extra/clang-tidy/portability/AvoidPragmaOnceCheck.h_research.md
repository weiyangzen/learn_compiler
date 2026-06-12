# Research: sources/llvm-project/clang-tools-extra/clang-tidy/portability/AvoidPragmaOnceCheck.h

## Purpose
This public declaration detects #pragma once in headers for projects that prefer conventional include guards. It belongs to the `portability` clang-tidy area and participates in the normal ClangTidyCheck matcher/diagnostic lifecycle. The file is 36 lines long in this checkout.

## Important APIs/data structures
- includes `"../ClangTidyCheck.h"`
- declares `class AvoidPragmaOnceCheck : public ClangTidyCheck`

## Control flow
- hooks preprocessor callbacks through `registerPPCallbacks` for include/directive-level analysis.

## Dependencies
- source-level include dependency `"../ClangTidyCheck.h"`
- depends on lexer/source-manager utilities for precise source ranges and fix-it text.
- depends on preprocessor callback APIs instead of only AST traversal.

## Integration points
- paired implementation is expected to define `AvoidPragmaOnceCheck` behavior and module registration includes this header.
- integrates with preprocessing before semantic AST checks by observing includes or pragmas directly.

## Risks
- language-standard gating affects whether matchers should run and whether suggested replacement APIs exist.

## Test/build signals
- this research was limited to `sources/llvm-project/clang-tools-extra/clang-tidy/portability/AvoidPragmaOnceCheck.h` and did not inspect external tests or unlisted project files.
- header build signal is compile-time: it must remain self-consistent with included base classes, declarations, and the paired `.cpp`.
