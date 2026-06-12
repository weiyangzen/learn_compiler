# Research: sources/llvm-project/clang-tools-extra/test/clang-change-namespace/macro.cpp

## Purpose
Tests in-place namespace movement involving a macro-defined using declaration and file pattern selection for whether the header is rewritten.

## Important APIs/Data Structures
Uses C++ namespace declarations, class declarations, aliases/macros where relevant, plus lit `RUN:`/`CHECK:` comments for command-line validation.

## Control Flow
The lit driver invokes `clang-change-namespace` with `-old_namespace`, `-new_namespace`, `--file_pattern`, optional in-place mode, then FileCheck validates rewritten namespace blocks and qualifications.

## Dependencies
Depends on the clang-change-namespace executable, FileCheck, lit substitutions, and for allow-list/macro cases the adjacent generated or input headers.

## Integration Points
Exercises clang-change-namespace rewrite behavior in the clang-tools-extra test suite.

## Risks
Namespace rewrite tests are sensitive to source spelling, macro expansion locations, and file pattern matching. Small changes can alter FileCheck line adjacency.

## Test/Build Signals
Pass signal is FileCheck matching expected rewritten namespace declarations, qualifications, or expected argument parsing diagnostics.
