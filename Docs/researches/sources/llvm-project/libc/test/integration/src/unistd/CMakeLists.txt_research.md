# Research: sources/llvm-project/libc/test/integration/src/unistd/CMakeLists.txt

## Purpose
Registers unistd integration tests for cwd, fork/wait, exec, and stack-smashing behavior.

## Important APIs/data structures
Uses `add_custom_target`, `add_dependencies`, `add_integration_test`, helper `add_executable` targets for exec children, and platform gating for stack protector testing.

## Control flow
Creates `unistd-integration-tests`, adds `getcwd_test` and `fork_test`, conditionally adds `stack_smashing_test` on Linux x86, builds helper executables, then registers `execv_test` and `execve_test` with environment `EXECV_TEST=PASS`.

## Dependencies
References libc wrappers for `getcwd`, `fork`, `gettid`, wait functions, `execv`, `execve`, signal, errno, and stack-check failure support.

## Integration points
Provides helper binaries that the exec tests replace child processes with.

## Risks
Runtime behavior depends on host process semantics, target OS, architecture, and executable output paths.

## Test/build signals
Signals include configured targets, helper executables under the binary directory, and the Linux/x86-only stack protector compile option `-fstack-protector-all`.
