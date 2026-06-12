# Research: sources/linux/tools/testing/selftests/exec/null-argv.c

## Purpose
Tests that `execve()` calls with NULL or empty argv are normalized to one empty string argument.

## Important APIs/Data Structures
`fork`, `waitpid`, `execve`, kselftest counters, and environment propagation.

## Control Flow
On first normal invocation the program prints a five-test plan and forks children that re-exec itself with explicit empty-string argv, NULL argv, NULL argv with envp, a `{NULL}` argv array, and that array with envp. In the re-execed child, seeing `argc == 1` and `argv[0]` as an empty string is success.

## Dependencies
Requires fork/exec support and a kernel with the argv normalization behavior under test.

## Integration Points
Exec ABI regression test for kernel argument vector handling.

## Risks
If the kernel preserves `argc == 0`, the child returns failure and parent reports nonzero exit. The macro returns from child on exec failure.

## Test/Build Signals
Five kselftest result lines; overall exit succeeds only if all planned tests pass.
