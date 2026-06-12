# Research: sources/linux/tools/testing/selftests/rseq/run_syscall_errors_test.sh

## Purpose
Runs the rseq syscall errno validation test with glibc rseq registration disabled so raw syscall failure cases are not masked by libc-owned registration.

## Important APIs/Data Structures
The script only manipulates `GLIBC_TUNABLES` and executes `./syscall_errors_test`.

## Control Flow
Control flow is a direct exec after environment setup.

## Dependencies
Depends on bash, the compiled `syscall_errors_test` binary, and glibc tunables.

## Integration Points
Connects the C errno matrix test to the kselftest runner/install layout.

## Risks
The wrapper cannot distinguish a missing binary from a real test failure except by shell exit status. Environment inheritance can affect tunable parsing.

## Test/Build Signals
Success is the child binary returning zero; failure is any nonzero exit.
