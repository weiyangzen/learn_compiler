# Research: sources/llvm-project/compiler-rt/test/builtins/Unit/gcc_personality_test_helper.cxx

## Purpose
This C++ helper completes the disabled GCC personality cleanup test. It records the addresses of C locals, validates that cleanup callbacks receive the same addresses during unwinding, throws from `done_bar`, and provides `main` to catch the exception.

## Important APIs/Data Structures
- `extern "C"` declarations match the C file's hooks and `foo` entry point.
- Static state: `foo_x`, `bar_x`, `foo_clean_called`, and `bar_clean_called`.
- Cleanup validators `foo_clean` and `bar_clean` abort if registration did not happen or if the cleanup pointer does not match the registered local.
- `done_bar` throws a string literal to force unwinding through `bar` and `foo`.

## Control Flow
`main` calls `foo` in a `try` block. `foo` calls `bar`; `bar` calls `done_bar`; `done_bar` throws. The catch block verifies that both cleanup callbacks ran, returning success only when both flags are set. Any missing cleanup or lack of exception reaches `abort`.

## Dependencies
Includes are `<stdlib.h>`, `<stdio.h>`. The file depends on `gcc_personality_test.c` for `foo` and `bar`, and on C++ exception runtime support during linking.

## Integration Points
Together with the C half, this file tests unwinder/personality behavior for cleanup attributes crossing C and C++ frames. It is not standalone in lit because it has no local `RUN` directive and depends on the disabled companion test.

## Risks
Because the companion test is unsupported, this helper is not an active build signal by itself. It is sensitive to name mangling, exception runtime availability, and cleanup attribute semantics during cross-language unwinding.

## Test/Build Signals
- No lit RUN line is present because this file is a helper/header consumed by other tests.
