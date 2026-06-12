# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/llvmlibc/restrict-system-libc-headers.cpp

## Purpose
This clang-tidy regression input records the expected behavior of llvmlibc-restrict-system-libc-headers for the constructs in this source file.

## Important APIs/Data Structures
- Checker under test: `llvmlibc-restrict-system-libc-headers`.
- Top-level execution is defined by file-local `RUN` comments.
- Includes: `<stdio.h>`, `<stdlib.h>`, `"string.h"`, `"stdatomic.h"`, `<stdatomic.h>`.
- Expected diagnostics are encoded with 3 `CHECK-MESSAGES` marker(s).
Representative expectations:
- `CHECK-MESSAGES: :[[@LINE-1]]:1: warning: system include stdio.h not allowed`
- `CHECK-MESSAGES: :[[@LINE-1]]:1: warning: system include stdlib.h not allowed`
- `CHECK-MESSAGES: :[[@LINE-1]]:1: warning: system include string.h not allowed`

## Control Flow
- Lit executes the `RUN` pipeline, then `%check_clang_tidy`, `clang-tidy`, or FileCheck-compatible assertions validate the checker result.
- Preprocessing resolves the local include list before clang-tidy analyzes the resulting translation unit.
- The source alternates compact trigger examples with positive and negative expectations so the checker behavior is exercised in source order.

## Dependencies
- Depends on LLVM lit substitutions such as `%s`, `%t`, and usually `%check_clang_tidy`; FileCheck-style comments provide the oracle.
- Header dependencies are intentionally synthetic or local: `<stdio.h>`, `<stdlib.h>`, `"string.h"`, `"stdatomic.h"`, `<stdatomic.h>`.
- Important command options: `-isystem`.

## Integration Points
- Integrated as a clang-tools-extra lit regression test for `llvmlibc-restrict-system-libc-headers`.
- Diagnostic integration is checked through `CHECK-MESSAGES` line and text patterns.

## Risks
- Relative line markers such as `[[ @LINE ]]` are sensitive to moving examples or expectations.

## Test/Build Signals
- Primary `RUN` signal: `%check_clang_tidy %s llvmlibc-restrict-system-libc-headers %t \` `-- -- -isystem %S/Inputs/system \` plus 1 more `RUN` line(s).
- FileCheck signal includes 3 diagnostic marker(s).
- Local size signal: 13 source line(s).
