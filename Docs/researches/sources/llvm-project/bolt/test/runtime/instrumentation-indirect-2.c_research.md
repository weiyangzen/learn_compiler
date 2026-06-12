# Research: sources/llvm-project/bolt/test/runtime/instrumentation-indirect-2.c

## Purpose
This runtime test checks BOLT indirect-call instrumentation across forked processes. It verifies that all indirect calls are recorded and that per-pid profile files do not mix child and parent calls.

## Important APIs/data structures
The file defines sixteen noinline functions `funcA` through `funcP`, an array of function pointers, and a `fork`-based split where child calls even-indexed entries and parent calls odd-indexed entries.

## Control flow
After `fork`, child starts at index zero and parent at index one. Each process calls every other function pointer with its pid and exits.

## Dependencies
It uses `%clang`, BOLT instrumentation modes, `bash`, `wait_file.sh`, `copy_file.py`, `cat`, `FileCheck`, Linux `fork`, and `fuser` feature support.

## Integration points
The test targets conservative indirect-call instrumentation, `--instrumentation-file-append-pid`, fork waiting, and profile file naming.

## Risks
Profiles can be truncated if files are read before children finish, and pid extraction depends on stable output. Incorrect instrumentation can collapse child and parent profiles.

## Test/build signals
Output and common profile must include all functions; copied child profile must include only `funcA/C/.../O`, and parent profile only `funcB/D/.../P`.
