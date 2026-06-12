# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/modernize/use-equals-default-cxx17.cpp

## Purpose
This small C++17 regression test checks how `modernize-use-equals-default` handles private trivial constructors and destructors in the C++17 language mode.

## Important APIs/Data Structures
The fixtures are `Priv` and `PrivOutOfLine`. They isolate private in-class destructor replacement and an out-of-line constructor definition.

## Control Flow
The single `RUN` line invokes `%check_clang_tidy -std=c++17` with delayed template parsing disabled and exceptions enabled. Diagnostics are expected on the private destructor and the out-of-line constructor body.

## Dependencies
The test depends only on the clang-tidy harness and C++17 parsing. No headers or library declarations are needed.

## Integration Points
It targets the check's special-member-function analysis and fix-it placement for private access sections and out-of-line definitions.

## Risks
The risk covered is that C++17 semantics or private access could suppress a valid defaulting recommendation, or that the fix could be inserted in the wrong declaration/definition location.

## Test/Build Signals
The `CHECK-MESSAGES` and `CHECK-FIXES` lines require warnings and replacements for `~Priv()` and `PrivOutOfLine::PrivOutOfLine()`.
