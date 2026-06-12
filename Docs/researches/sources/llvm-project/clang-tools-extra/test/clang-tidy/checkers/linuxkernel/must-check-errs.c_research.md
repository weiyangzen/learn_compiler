# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/linuxkernel/must-check-errs.c

## Purpose
This C regression test verifies linuxkernel-must-check-errs diagnostics when Linux kernel error helpers or must-check functions return values that are ignored.

## Important APIs/Data Structures
- Checker under test: `linuxkernel-must-check-errs`.
- Top-level execution is defined by file-local `RUN` comments.
- Macros modeled: `__must_check`.
- Callable declarations/examples include: `ERR_PTR`, `PTR_ERR`, `IS_ERR`, `IS_ERR_OR_NULL`, `ERR_CAST`, `PTR_ERR_OR_ZERO`, `f`, `f2`, `f3`.
- Expected diagnostics are encoded with 7 `CHECK-MESSAGES` marker(s).
Representative expectations:
- `CHECK-MESSAGES: :[[@LINE-1]]:3: warning: result from function 'ERR_PTR' is unused`
- `CHECK-MESSAGES: :[[@LINE-1]]:3: warning: result from function 'PTR_ERR' is unused`
- `CHECK-MESSAGES: :[[@LINE-1]]:3: warning: result from function 'IS_ERR' is unused`

## Control Flow
- Lit executes the `RUN` pipeline, then `%check_clang_tidy`, `clang-tidy`, or FileCheck-compatible assertions validate the checker result.
- The source alternates compact trigger examples with positive and negative expectations so the checker behavior is exercised in source order.

## Dependencies
- Depends on LLVM lit substitutions such as `%s`, `%t`, and usually `%check_clang_tidy`; FileCheck-style comments provide the oracle.

## Integration Points
- Integrated as a clang-tools-extra lit regression test for `linuxkernel-must-check-errs`.
- Diagnostic integration is checked through `CHECK-MESSAGES` line and text patterns.

## Risks
- Relative line markers such as `[[ @LINE ]]` are sensitive to moving examples or expectations.
- Macro examples cover source-location behavior; simplifying them can remove important coverage.

## Test/Build Signals
- Primary `RUN` signal: `%check_clang_tidy %s linuxkernel-must-check-errs %t`.
- FileCheck signal includes 7 diagnostic marker(s).
- Local size signal: 43 source line(s).
