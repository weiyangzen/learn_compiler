# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/bugprone/argument-comment.cpp

## Purpose
Tests `bugprone-argument-comment`, validating that comments naming call arguments match callee parameter names.

## Important APIs/Data Structures
Uses functions, constructors, callback templates, variadic templates, macros, namespaces, implicit constructors, edit-distance cases, and included declarations. Includes: `#include <vector>`, `#include "header-with-decl.h"`, `#include "system-header-with-decl.h"`. Key macros include `#define FALSE 0`. Representative declarations: `void ffff(int xxxx, int yyyy);`; `void f(int x, int y);`; `void g() {`; `struct C {`; `struct Closure {};`.

## Control Flow
The test starts with direct mismatches and matching comments, moves through constructor and callback patterns, template/variadic handling, underscore-insensitive matching, implicit-conversion suppression, edit-distance-based fix choices, and include-driven declarations. The source has 154 lines, 26 CHECK directives, and 9 warning-expectation lines, so its behavior is primarily specified by lit assertions rather than executable runtime output.

## Dependencies
Uses `%check_clang_tidy` with `Inputs/argument-comment` on the include path. RUN lines: `RUN: %check_clang_tidy %s bugprone-argument-comment %t -- -- -I %S/Inputs/argument-comment`

## Integration Points
This is the broad baseline for argument-comment diagnostics, notes pointing to parameter declarations, and conservative fix-its. The report scope is limited to this listed file and any direct local fixture relationship visible from its includes or path.

## Risks
False fixes are possible when comments intentionally use domain names or when parameter declarations come from macros/system headers. The test encodes cases where the checker warns but does not fix.

## Test/Build Signals
Build/test signal is the lit RUN command count (1) for clang-tidy. Fix-it behavior is asserted by 8 `CHECK-FIXES` lines. Diagnostic behavior is asserted by 26 total CHECK lines.
