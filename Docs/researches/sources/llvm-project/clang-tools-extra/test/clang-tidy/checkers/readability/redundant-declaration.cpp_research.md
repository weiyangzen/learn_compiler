# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/readability/redundant-declaration.cpp

## Purpose
Main C++ test for `readability-redundant-declaration`, including variables, arrays, functions, friends, templates, macros, extern inline, and `extern "C"` ranges.

## Important APIs/Data Structures
Uses namespace `std` stubs for allocation declarations, class static data, friend declarations, templates, macro declaration helpers, and MS compatibility flags.

## Control Flow
Multiple RUN lines compare normal, MS-compatible, and non-MS-compatible behavior. Expected diagnostics/fixes remove or comment redundant declarations while preserving required friend/template and macro forms.

## Dependencies
Depends on C++ semantic redeclaration chains, linkage rules, macro handling, and command-line flags `-fms-compatibility`, `-fno-ms-compatibility`, and `-DEXTERNINLINE`.

## Integration Points
Central regression fixture for redundant-declaration analysis across C++ language and platform compatibility modes.

## Risks
Declaration removal can break name lookup, friendship, linkage, or extern inline semantics. The `extern "C"` same-line case is a high-risk source-range deletion scenario.

## Test/Build Signals
Passing requires all suffix-specific diagnostics and fixes, including NOMSCOMPAT-only extern-inline behavior.
