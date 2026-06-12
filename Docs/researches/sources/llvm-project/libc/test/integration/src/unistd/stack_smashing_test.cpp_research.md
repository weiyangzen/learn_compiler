# Research: sources/llvm-project/libc/test/integration/src/unistd/stack_smashing_test.cpp

## Purpose
Linux x86 integration test for stack protector failure behavior and normal fork/wait operation under stack-protector instrumentation.

## Important APIs/data structures
Uses `fork`, `wait`, wait status macros, `LIBC_NAMESPACE::cpp::string`, low-level `write_to_stderr`, and CMake-applied `-fstack-protector-all`.

## Control flow
One helper forks a child that exits normally. Another forks a child that intentionally corrupts stack-protected state and expects abnormal termination; the parent waits and checks status.

## Dependencies
Depends on libc stack check failure implementation, process/wait wrappers, pthread-atfork dependency linkage, signal headers, and integration assertions.

## Integration points
Connects compiler-inserted stack protector calls to libc's `__stack_chk_fail` implementation inside an integration test.

## Risks
Highly compiler-, OS-, and architecture-sensitive; optimizer changes can affect whether corruption is detected.

## Test/build signals
Configured only for Linux x86; passing requires the normal child to exit and the corrupted child to terminate abnormally.
