# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/llvm/include-order.cpp

## Purpose
This regression test validates llvm-include-order sorting and grouping rules for local, LLVM, Clang, gtest/gmock, C system, and C++ system includes.

## Important APIs/Data Structures
- Checker under test: `llvm-include-order`.
- Top-level execution is defined by file-local `RUN` comments.
- Includes: `"j.h"`, `"gtest/foo.h"`, `"gmock/foo.h"`, `"i.h"`, `<s.h>`, `<a.h>`, `"llvm/a.h"`, `"clang/b.h"`, `"clang-c/c.h" // hi`, `"llvm-c/d.h" // -c`, `"b.h"`, `"a.h"`, plus 2 more.
- Expected diagnostics are encoded with 3 `CHECK-MESSAGES` marker(s).
- Expected fixes are encoded with 16 `CHECK-FIXES` marker(s).
Representative expectations:
- `CHECK-MESSAGES: [[@LINE+2]]:1: warning: #includes are not sorted properly`
- `CHECK-FIXES: #include "j.h"`
- `CHECK-FIXES-NEXT: #include "i.h"`

## Control Flow
- Lit executes the `RUN` pipeline, then `%check_clang_tidy`, `clang-tidy`, or FileCheck-compatible assertions validate the checker result.
- Preprocessing resolves the local include list before clang-tidy analyzes the resulting translation unit.
- The source alternates compact trigger examples with positive and negative expectations so the checker behavior is exercised in source order.

## Dependencies
- Depends on LLVM lit substitutions such as `%s`, `%t`, and usually `%check_clang_tidy`; FileCheck-style comments provide the oracle.
- Header dependencies are intentionally synthetic or local: `"j.h"`, `"gtest/foo.h"`, `"gmock/foo.h"`, `"i.h"`, `<s.h>`, `<a.h>`, `"llvm/a.h"`, `"clang/b.h"`, `"clang-c/c.h" // hi`, `"llvm-c/d.h" // -c`, plus 4 more.
- Important command options: `-isystem`.

## Integration Points
- Integrated as a clang-tools-extra lit regression test for `llvm-include-order`.
- Diagnostic integration is checked through `CHECK-MESSAGES` line and text patterns.
- Fix-it integration is checked by matching rewritten output against `CHECK-FIXES` patterns.

## Risks
- Relative line markers such as `[[ @LINE ]]` are sensitive to moving examples or expectations.
- Fix checks are whitespace- and token-sensitive, especially around qualifiers, namespaces, macros, and comments.

## Test/Build Signals
- Primary `RUN` signal: `%check_clang_tidy %s llvm-include-order %t -- -- -isystem %S/../Inputs/Headers`.
- FileCheck signal includes 3 diagnostic marker(s), 16 fix marker(s).
- Local size signal: 46 source line(s).
