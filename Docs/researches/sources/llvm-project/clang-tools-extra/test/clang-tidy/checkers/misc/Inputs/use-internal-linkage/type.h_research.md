# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/misc/Inputs/use-internal-linkage/type.h

## Purpose
This fixture supports misc-use-internal-linkage tests by separating public header declarations from implementation fragments that may be candidates for internal linkage.

## Important APIs/Data Structures
- Role: include/input fixture rather than a standalone checker invocation.
- Types modeled: `EnumDeclaredInHeader`, `StructDeclaredInHeader`, `ClassDeclaredInHeader`, `TemplateDeclaredInHeader`.

## Control Flow
- No standalone lit command exists in this file; control reaches it through preprocessing from a neighboring test.
- The source alternates compact trigger examples with positive and negative expectations so the checker behavior is exercised in source order.

## Dependencies
- Depends on the including test to supply the lit command, include paths, and checker configuration.

## Integration Points
- Integrated as support data for one or more neighboring clang-tidy lit tests.

## Risks
- Because the file is a fixture, edits can change including tests without any local `RUN` line in this file.
- Template cases can vary with language mode and delayed-template-parsing settings.

## Test/Build Signals
- No direct `RUN` line; build signal is indirect through tests that include this fixture.
- No diagnostic/fix markers in this file; for standalone tests this usually asserts a clean run, and for fixtures the including test supplies expectations.
- Local size signal: 11 source line(s).
