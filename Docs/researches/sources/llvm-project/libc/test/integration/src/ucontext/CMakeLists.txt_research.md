# Research: sources/llvm-project/libc/test/integration/src/ucontext/CMakeLists.txt

## Purpose
Defines the ucontext integration test suite and registers the hermetic `ucontext_test`.

## Important APIs/data structures
Uses CMake `add_libc_integration_test_suite` and `add_integration_test`. The test target lists `ucontext_test.cpp` as its source.

## Control flow
CMake creates `libc-ucontext-integration-tests`, then adds `ucontext_test` to that suite with explicit dependencies on ucontext types and entry points.

## Dependencies
Depends on `libc.include.llvm-libc-types.ucontext_t`, `libc.src.ucontext.getcontext`, and `libc.src.ucontext.setcontext`.

## Integration points
Connects the assembly-sensitive ucontext test to the integration test build graph.

## Risks
Missing architecture support or incorrect dependency naming will surface at configure or link time rather than during runtime assertions.

## Test/build signals
Expected build signal is creation of the integration target; runtime signal comes from `ucontext_test.cpp`.
