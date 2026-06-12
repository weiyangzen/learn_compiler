# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/google/runtime-int.c

## Purpose
This regression test checks google-runtime-int integer-width diagnostics and replacement names under the file-specific language mode and configuration.

## Important APIs/Data Structures
- Checker under test: `google-runtime-int`.
- Top-level execution is defined by file-local `RUN` comments.
- Callable declarations/examples include: `a`, `b`, `bar`, `qux`.

## Control Flow
- Lit executes the `RUN` pipeline, then `%check_clang_tidy`, `clang-tidy`, or FileCheck-compatible assertions validate the checker result.
- The source alternates compact trigger examples with positive and negative expectations so the checker behavior is exercised in source order.

## Dependencies
- Depends on LLVM lit substitutions such as `%s`, `%t`, and usually `%check_clang_tidy`; FileCheck-style comments provide the oracle.
- Important command options: `-x c`.

## Integration Points
- Integrated as a clang-tools-extra lit regression test for `google-runtime-int`.

## Risks
- Relative line markers such as `[[ @LINE ]]` are sensitive to moving examples or expectations.

## Test/Build Signals
- Primary `RUN` signal: `clang-tidy -checks=-*,google-runtime-int %s -- -x c 2>&1 | not grep 'warning:\|error:'`.
- No diagnostic/fix markers in this file; for standalone tests this usually asserts a clean run, and for fixtures the including test supplies expectations.
- The command explicitly checks that no warnings or errors are produced.
- Local size signal: 27 source line(s).
