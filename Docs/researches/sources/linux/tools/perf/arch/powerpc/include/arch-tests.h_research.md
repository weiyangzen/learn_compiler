# Research: sources/linux/tools/perf/arch/powerpc/include/arch-tests.h

## Purpose
- Declares the PowerPC architecture test-suite array exported to perf's generic test runner.

## Important APIs/Data Structures
- `extern struct test_suite *arch_tests[]` is the architecture test registry.
- The include guard `ARCH_TESTS_H` scopes the declaration.

## Control Flow
- The header provides no control flow; the test runner iterates the array defined in PowerPC test code.
- Consumers include it to reference architecture tests without knowing individual suite definitions.

## Dependencies
- Requires `struct test_suite` to be visible or forward-compatible at inclusion sites.
- Pairs with `tests/arch-tests.c` for the definition.

## Integration Points
- Connects PowerPC-specific tests to the generic `perf test` infrastructure.
- Keeps the public PowerPC test surface limited to the suite array.

## Risks
- If the array definition is omitted or renamed, link failures occur.
- Adding test functions without registering them in the array leaves them unreachable.

## Test/Build Signals
- Build signal is successful linking of PowerPC perf tests.
- Runtime signal is `perf test` listing PowerPC architecture suites when built for PowerPC.
