# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/misc/Inputs/bar.h

## Purpose
This is a clang-tidy input fixture. It supplies small declarations or include relationships used by nearby tests while avoiding dependencies on real external headers.

## Important APIs/Data Structures
- Role: include/input fixture rather than a standalone checker invocation.
- Includes: `"baz.h"`, `"private.h"`.
- Callable declarations/examples include: `bar`.

## Control Flow
- No standalone lit command exists in this file; control reaches it through preprocessing from a neighboring test.
- Preprocessing resolves the local include list before clang-tidy analyzes the resulting translation unit.
- The source alternates compact trigger examples with positive and negative expectations so the checker behavior is exercised in source order.

## Dependencies
- Depends on the including test to supply the lit command, include paths, and checker configuration.
- Header dependencies are intentionally synthetic or local: `"baz.h"`, `"private.h"`.

## Integration Points
- Integrated as support data for one or more neighboring clang-tidy lit tests.

## Risks
- Because the file is a fixture, edits can change including tests without any local `RUN` line in this file.

## Test/Build Signals
- No direct `RUN` line; build signal is indirect through tests that include this fixture.
- No diagnostic/fix markers in this file; for standalone tests this usually asserts a clean run, and for fixtures the including test supplies expectations.
- Local size signal: 4 source line(s).
