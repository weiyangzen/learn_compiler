# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/performance/trivially-destructible-module.cpp
## Purpose
This source is a clang-tidy test asset for `performance-trivially-destructible`. It checks cases where destructors prevent trivial destructibility and can be removed or defaulted safely. This module-oriented variant covers destructor triviality behavior when classes are compiled in a module-related test shape. The file has 61 source lines, 2 diagnostic expectation markers, 1 fix-it expectation markers, and 0 note expectation markers.

## Important APIs/Data Structures
- Checker or fixture role: `performance-trivially-destructible`
- Key classes/structs: `struct A {`, `struct X {`, `struct B {`
- Representative functions: `main`
- Preprocessor entries: `#pragma once`
Representative declarations and stubs used by the matcher include:
- `#pragma once`
- `int x;`
- `int main() {`

## Control Flow
The lit `RUN` line invokes `%check_clang_tidy`, Clang parses this file with the requested options, the checker matches the marked declarations or expressions, and FileCheck validates the expected warnings, notes, and fix-it output.
The observable test flow is anchored by these sampled expectations:
- `message: header.h:19:5: warning: class 'B' can be made trivially destructible`
- `message: :[[@LINE-1]]:4: note: destructor definition is here`
- `fix: // to-be-removed`

## Dependencies
- Direct includes/imports: `#include "header.h"`
- Lit dependency: `%check_clang_tidy` plus FileCheck prefixes embedded in comments.
- Semantically depends on Clang AST typing, value category, overload resolution, and clang-tidy diagnostic/fix-it plumbing.

## Integration Points
This file integrates with the clang-tidy test suite as the focused regression surface for `performance-trivially-destructible`. It binds checker options, synthetic standard-library stubs or local helper types, and FileCheck expectations into a single lit test.

## Risks
The main maintenance risk is fixture drift: small edits to line-sensitive `CHECK` annotations, type spelling, overload sets, or include paths can make the test stop covering the intended matcher behavior.
Fix-it checks are line and whitespace sensitive, so changes to formatting style or include insertion order must be reflected in `CHECK-FIXES`.
Many assertions use relative line references; inserting or deleting nearby lines can invalidate otherwise correct behavior.

## Test/Build Signals
- Standalone lit test: yes; primary command(s): `rm -rf %t`; `mkdir -p %t`; `split-file %s %t`; `%clang -std=c++20 -x c++-module --precompile %t/mymodule.cppm -o %t/mymodule.pcm -I%t`
- Expected diagnostic assertions: 2 sampled/unique lines captured from `CHECK-MESSAGES`.
- Expected fix-it assertions are present through `CHECK-FIXES`, so formatting and inserted tokens are build signals.
- Language mode is C++ or header parsing under the driver command.
