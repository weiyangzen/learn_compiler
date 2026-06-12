# Research: sources/llvm-project/lldb/include/lldb/Utility/LLDBAssert.h

## Purpose
`LLDBAssert.h` defines LLDB-specific assertion macros and hooks. It allows assertions to report expression, function, file, line, optional messages, and backtrace/prompt data through a configurable callback.

## Important APIs/Data Structures
The macros expand around a static `std::once_flag`, ensuring repeated failures at the same assertion site can be controlled by `_lldb_assert`. The API surface includes `_lldb_assert`, `LLDBAssertCallback`, and `SetLLDBAssertCallback`.

## Control Flow
An assertion macro evaluates the expression. On failure it calls `_lldb_assert` with source metadata and a site-local `once_flag`. A registered callback can receive the formatted message, backtrace, and prompt text for IDE or test harness handling.

## Dependencies
The header depends on LLVM `StringRef` and standard `<mutex>`.

## Integration Points
LLDB internals use these assertions where standard `assert` is not enough or where failure reporting needs debugger-specific behavior. `SharedCluster` includes it for invariant checks.

## Risks
Assertions must not introduce side effects in expressions because they may be disabled or evaluated differently by build configuration. Callback behavior must avoid recursion into failing assertion paths. Site-local `once_flag` use means behavior differs from ordinary always-print assertions.

## Test/Build Signals
Tests can install a callback and force controlled assertion failures in assertion-enabled builds. Compile checks should verify macro expansion in functions and templates.
