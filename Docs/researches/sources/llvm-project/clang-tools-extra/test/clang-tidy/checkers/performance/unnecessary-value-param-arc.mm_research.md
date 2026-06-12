# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/performance/unnecessary-value-param-arc.mm
## Purpose
This source is a clang-tidy test asset for `performance-unnecessary-value-param`. It checks parameters passed by value when a const reference or explicit move would avoid unnecessary copies. This Objective-C++ ARC variant checks that the value-parameter matcher does not mis-handle Objective-C lifetime semantics. The file has 16 source lines, 0 diagnostic expectation markers, 0 fix-it expectation markers, and 0 note expectation markers.

## Important APIs/Data Structures
- Checker or fixture role: `performance-unnecessary-value-param`
- Representative functions: `foo`, `bar`, `baz`
Representative declarations and stubs used by the matcher include:
- `void foo(id object) { }`
- `void bar(__unsafe_unretained id object) { }`
- `void baz(Class c) { }`

## Control Flow
The lit `RUN` line invokes `%check_clang_tidy`, Clang parses this file with the requested options, the checker matches the marked declarations or expressions, and FileCheck validates the expected warnings, notes, and fix-it output.

## Dependencies
- Lit dependency: `%check_clang_tidy` plus FileCheck prefixes embedded in comments.
- Semantically depends on Clang AST typing, value category, overload resolution, and clang-tidy diagnostic/fix-it plumbing.

## Integration Points
This file integrates with the clang-tidy test suite as the focused regression surface for `performance-unnecessary-value-param`. It binds checker options, synthetic standard-library stubs or local helper types, and FileCheck expectations into a single lit test.

## Risks
The main maintenance risk is fixture drift: small edits to line-sensitive `CHECK` annotations, type spelling, overload sets, or include paths can make the test stop covering the intended matcher behavior. This checker is sensitive to ABI-facing signatures, template instantiation, delayed parsing, include insertion, and move-vs-reference fix-it selection.

## Test/Build Signals
- Standalone lit test: yes; primary command(s): `clang-tidy %s -checks=-*,performance-unnecessary-value-param -- \`; `-xobjective-c++ -fobjc-abi-version=2 -fobjc-arc | count 0`
- Language mode is Objective-C++, so ARC/runtime flags in the run line are part of the signal.
