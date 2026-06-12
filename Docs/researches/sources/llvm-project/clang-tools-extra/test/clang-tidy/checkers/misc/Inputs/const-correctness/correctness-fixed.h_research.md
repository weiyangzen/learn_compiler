# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/misc/Inputs/const-correctness/correctness-fixed.h

## Purpose
This fixture supports misc-const-correctness tests with header-visible declarations used to distinguish safe const suggestions from API-affecting changes.

## Important APIs/Data Structures
- Role: include/input fixture rather than a standalone checker invocation.
- Types modeled: `S`.
- Callable declarations/examples include: `method`, `func_with_ref_param`, `func_mixed_params`, `multi_decl_func`.

## Control Flow
- No standalone lit command exists in this file; control reaches it through preprocessing from a neighboring test.
- The checker tracks variable or parameter uses through assignments, calls, casts, and template contexts before deciding whether adding const is valid.

## Dependencies
- Depends on the including test to supply the lit command, include paths, and checker configuration.

## Integration Points
- Integrated as support data for one or more neighboring clang-tidy lit tests.

## Risks
- Because the file is a fixture, edits can change including tests without any local `RUN` line in this file.

## Test/Build Signals
- No direct `RUN` line; build signal is indirect through tests that include this fixture.
- No diagnostic/fix markers in this file; for standalone tests this usually asserts a clean run, and for fixtures the including test supplies expectations.
- Local size signal: 11 source line(s).
