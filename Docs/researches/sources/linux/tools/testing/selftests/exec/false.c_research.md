# Research: sources/linux/tools/testing/selftests/exec/false.c

## Purpose
Tiny static executable fixture that always exits with status 1.

## Important APIs/Data Structures
Only `main(void)` returning `1`.

## Control Flow
The program immediately returns nonzero; it has no branches or dependencies inside the source.

## Dependencies
Compiled by the exec Makefile, usually statically, for use as known executable payload data.

## Integration Points
Used by `check-exec.c` to fill test files/memfds and by Makefile-generated fixtures as an executable that should not be run except through preflight checks.

## Risks
If accidentally executed instead of checked, its failure exit can make a harness report an error, which is why tests use `AT_EXECVE_CHECK` when appropriate.

## Test/Build Signals
Build success creates `false`; runtime exit is always 1.
