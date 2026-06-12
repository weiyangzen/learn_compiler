# Research: sources/llvm-project/libc/test/integration/src/unistd/execv_test.cpp

## Purpose
Integration test for `execv`, checking replacement with a normally exiting helper and a signal-terminating helper after `fork`.

## Important APIs/data structures
Uses `fork`, `execv`, `waitpid`, `WIFEXITED`, `WEXITSTATUS`, `WTERMSIG`, and helper executable paths supplied through argv.

## Control flow
Each helper forks. In the child, `execv(argv[1 or 2], nullptr)` replaces the process. In the parent, `waitpid` checks either normal exit status `0` or termination by `SIGUSR1`.

## Dependencies
Depends on libc unistd and wait wrappers, `<signal.h>`, `<sys/wait.h>`, and the CMake-built helper executables.

## Integration points
Integrates libc process replacement with build-system-provided binaries and the integration test runner.

## Risks
Path handling and environment setup are external to this file; failed exec can look like child-process failure.

## Test/build signals
Passing requires positive fork/wait pids, normal helper exit status `0`, and signal helper termination by `SIGUSR1`.
