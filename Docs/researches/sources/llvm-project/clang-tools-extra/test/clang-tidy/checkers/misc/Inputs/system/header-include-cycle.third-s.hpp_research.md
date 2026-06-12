# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/misc/Inputs/system/header-include-cycle.third-s.hpp

## Purpose
This fixture participates in the misc header include cycle graph. The filename suffix identifies whether it is a direct, self, normal, or system-header edge used by the consuming cycle test.

## Important APIs/Data Structures
- Role: include/input fixture rather than a standalone checker invocation.
- Includes: `"header-include-cycle.fourth-s.hpp"`.

## Control Flow
- No standalone lit command exists in this file; control reaches it through preprocessing from a neighboring test.
- Preprocessing resolves the local include list before clang-tidy analyzes the resulting translation unit.
- The important path is preprocessor include traversal through the cycle fixture graph.

## Dependencies
- Depends on the including test to supply the lit command, include paths, and checker configuration.
- Header dependencies are intentionally synthetic or local: `"header-include-cycle.fourth-s.hpp"`.

## Integration Points
- Integrated as support data for one or more neighboring clang-tidy lit tests.
- The `Inputs/system` location lets tests model system-header include handling.

## Risks
- Because the file is a fixture, edits can change including tests without any local `RUN` line in this file.
- Include guards and include order are part of the cycle-detection scenario.

## Test/Build Signals
- No direct `RUN` line; build signal is indirect through tests that include this fixture.
- No diagnostic/fix markers in this file; for standalone tests this usually asserts a clean run, and for fixtures the including test supplies expectations.
- Local size signal: 2 source line(s).
