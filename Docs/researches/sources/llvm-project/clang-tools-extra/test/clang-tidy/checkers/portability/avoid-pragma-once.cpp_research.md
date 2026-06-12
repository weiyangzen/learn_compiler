# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/portability/avoid-pragma-once.cpp
## Purpose
This source is a clang-tidy test asset for `portability-avoid-pragma-once`. It checks headers that use `#pragma once` and reports the portability preference for include guards. The file has 15 source lines, 3 diagnostic expectation markers, 0 fix-it expectation markers, and 0 note expectation markers.

## Important APIs/Data Structures
- Checker or fixture role: `portability-avoid-pragma-once`
- No concrete declarations; this fixture is intentionally minimal or empty so include handling is the observable behavior.

## Control Flow
The lit `RUN` line invokes `%check_clang_tidy`, Clang parses this file with the requested options, the checker matches the marked declarations or expressions, and FileCheck validates the expected warnings, notes, and fix-it output.
The observable test flow is anchored by these sampled expectations:
- `message: lib0.h:1:1:  warning: avoid 'pragma once' directive; use include guards instead`
- `message: lib1.h:1:1:  warning: avoid 'pragma once' directive; use include guards instead`
- `message: lib2.h:1:1:  warning: avoid 'pragma once' directive; use include guards instead`

## Dependencies
- Direct includes/imports: `#include "lib0.h"`, `#include "lib1.h"`, `#include "lib2.h"`
- Lit dependency: `%check_clang_tidy` plus FileCheck prefixes embedded in comments.
- Semantically depends on preprocessor include classification, target syntax support, or portability checker options.

## Integration Points
This file integrates with the clang-tidy test suite as the focused regression surface for `portability-avoid-pragma-once`. It binds checker options, synthetic standard-library stubs or local helper types, and FileCheck expectations into a single lit test.

## Risks
The main maintenance risk is fixture drift: small edits to line-sensitive `CHECK` annotations, type spelling, overload sets, or include paths can make the test stop covering the intended matcher behavior.

## Test/Build Signals
- Standalone lit test: yes; primary command(s): `%check_clang_tidy %s portability-avoid-pragma-once %t \`; `-- --header-filter='.*' --  -I%S/Inputs/avoid-pragma-once`
- Expected diagnostic assertions: 3 sampled/unique lines captured from `CHECK-MESSAGES`.
- Language mode is C++ or header parsing under the driver command.
