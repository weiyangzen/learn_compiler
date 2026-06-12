# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/readability/isolate-declaration.c

## Purpose
C-language coverage for `readability-isolate-declaration`, proving the check is not limited to C++ declarator syntax.

## Important APIs/Data Structures
Contains a simple C function with a comma-separated declaration. The relevant data structure is the C declarator list, not C++ classes or templates.

## Control Flow
The file declares multiple variables in one statement, expects one readability warning, and verifies the rewritten C source splits the declaration into separate statements.

## Dependencies
Uses the default `%check_clang_tidy` C/C++ test wrapper without includes. It relies on clang choosing C mode from the `.c` extension.

## Integration Points
Provides language-mode coverage for the same check used by the C++ isolate-declaration tests.

## Risks
C declarators have different corner cases than C++. The main risk is a fix that assumes C++ features or emits C++-only syntax in a C file.

## Test/Build Signals
Passing requires one diagnostic and two fix lines from the default clang-tidy test invocation.
