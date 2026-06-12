# Research: sources/llvm-project/libc/test/integration/src/__support/threads/CMakeLists.txt

## Purpose
Registers integration tests for internal thread-support primitives, including condition variables, futex requeue, detach, TLS, and exit behavior.

## Important APIs and Data Structures
CMake targets/declarations `libc-support-threads-integration-tests`, `thread_detach_test`, `thread_tls_test`, `main_exit_test`, `double_exit_test`, `futex_requeue_test`, `cndvar_test`.

## Control Flow
CMake processes this file declaratively, creating or extending `libc-support-threads-integration-tests`, `thread_detach_test`, `thread_tls_test`, `main_exit_test`, `double_exit_test`, `futex_requeue_test`, `cndvar_test` and adding dependencies/subdirectories so the parent test target can build or run them.

## Dependencies
No textual includes are present; dependencies are expressed by CMake declarations or shared constants.

## Integration Points
This is itself an integration point: parent CMake files include it to register test targets, dependencies, or child directories in the LLVM libc test graph.

## Risks
Incorrect target dependencies or conditional registration can omit coverage or break only selected build configurations. Concurrency timing, timeout values, and scheduler behavior can make failures intermittent if synchronization is under-specified.

## Test and Build Signals
Successful CMake configure/generation should expose `libc-support-threads-integration-tests`, `thread_detach_test`, `thread_tls_test`, `main_exit_test`, `double_exit_test`, `futex_requeue_test`, `cndvar_test` without unresolved dependencies.
