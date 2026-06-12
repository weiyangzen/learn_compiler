# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/misc/Inputs/override-with-different-visibility/test-system-header.h

## Purpose
This is a clang-tidy input fixture. It supplies small declarations or include relationships used by nearby tests while avoiding dependencies on real external headers.

## Important APIs/Data Structures
- Role: include/input fixture rather than a standalone checker invocation.
- Namespaces modeled: `sys`.
- Types modeled: `Base`, `Derived:`.
- Callable declarations/examples include: `publicF`.

## Control Flow
- No standalone lit command exists in this file; control reaches it through preprocessing from a neighboring test.
- The source alternates compact trigger examples with positive and negative expectations so the checker behavior is exercised in source order.

## Dependencies
- Depends on the including test to supply the lit command, include paths, and checker configuration.

## Integration Points
- Integrated as support data for one or more neighboring clang-tidy lit tests.

## Risks
- Because the file is a fixture, edits can change including tests without any local `RUN` line in this file.
- Namespace spelling, nesting, attributes, and closing comments are part of the expected behavior.

## Test/Build Signals
- No direct `RUN` line; build signal is indirect through tests that include this fixture.
- No diagnostic/fix markers in this file; for standalone tests this usually asserts a clean run, and for fixtures the including test supplies expectations.
- Local size signal: 14 source line(s).
