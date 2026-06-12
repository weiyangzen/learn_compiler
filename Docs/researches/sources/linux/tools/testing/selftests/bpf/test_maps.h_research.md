# Research: sources/linux/tools/testing/selftests/bpf/test_maps.h

## Purpose
This header provides shared assertions and retry type declarations for map selftests.

## Important APIs/Data Structures
`CHECK(condition, tag, format...)` prints a failure tag, function, line, and formatted diagnostic to `stderr`, then exits the process. `typedef bool (*retry_for_error_fn)(int err)` defines a retry predicate signature. `map_update_retriable()` is declared for reuse by other map tests.

## Control Flow
The `CHECK` macro evaluates a condition inline; when true, it emits diagnostics and calls `exit(-1)`. There are no functions implemented in this header.

## Dependencies
It includes `stdio.h`, `stdlib.h`, and `stdbool.h`. It depends on callers supplying valid printf-style format arguments.

## Integration Points
`test_maps.c` and related map tests include this header for uniform failure handling and retriable update declaration.

## Risks
The macro exits immediately, so callers cannot clean up resources after a failure. It also evaluates the condition once but embeds variadic formatting directly, so misuse can produce compile-time or runtime formatting issues.

## Test/Build Signals
Build success confirms declarations match implementation. Runtime failures are explicit `CHECK` diagnostics ending the test process.
