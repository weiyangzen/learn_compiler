# Research: sources/llvm-project/compiler-rt/lib/sanitizer_common/tests/sanitizer_thread_arg_retval_test.cpp

## Purpose
This test validates sanitizer tracking of pthread-style thread start arguments and return values.

## Important APIs/Data Structures
It uses `ThreadArgRetval`, `Mutex`, and fixed test pointers for argument, routine, and retval. APIs under test include create-fail handling, create/run/join/detach orderings, reuse behavior, and locked enumeration of tracked pointers.

## Control Flow
Tests model different lifecycle sequences: creation failure, create-run-join, create-join-run, create-run-detach, create-detach-run, create-run-join with ID reuse, and `GetAllPtrsLocked` while holding the internal lock.

## Dependencies
The file depends on `sanitizer_thread_arg_retval.h`, `sanitizer_mutex.h`, and GoogleTest.

## Integration Points
Thread argument/retval tracking supports leak checking and root scanning by preserving pointers passed through thread lifecycle APIs.

## Risks
The tests are stateful and order-sensitive; missing cleanup or incorrect reuse handling can leak tracked pointers into later cases.

## Test/Build Signals
Passing indicates thread pointer tracking survives normal, failed, detached, joined, and reused lifecycle paths.
