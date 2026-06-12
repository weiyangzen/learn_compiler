# Research: sources/linux/tools/testing/selftests/efivarfs/create-read.c

## Purpose
Helper program proving that reading a newly created efivarfs variable before writing data returns EOF.

## Important APIs/Data Structures
`open(path, O_RDWR|O_CREAT, 0600)`, `read`, `close`, errno/perror handling.

## Control Flow
The program requires a path argument, opens it as a new variable, attempts to read four bytes, and succeeds only if `read()` returns zero. It closes the fd and exits success.

## Dependencies
Requires caller-provided efivarfs variable path and permissions to create variables.

## Integration Points
Called by `efivarfs.sh` in `test_create_read` to validate new-variable read semantics and subsequent cleanup behavior.

## Risks
It assumes the shell test uses a unique GUID path. If firmware or efivarfs rejects creation, the helper fails before reaching the EOF check.

## Test/Build Signals
Exit zero means EOF was observed; nonzero prints a usage, open, or read-semantics error.
