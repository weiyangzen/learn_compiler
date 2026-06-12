# Research: sources/gcc/libiberty/tmpnam.c

## Purpose
Provides a fallback `tmpnam` implementation for systems that lack it, while explicitly warning that the API is inherently insecure.

## Important APIs/Data Structures
Public API: `char *tmpnam (char *s)`. Important static state is `tmpnam_buffer` and the process-local `tmpnam_counter`.

## Control Flow
The function chooses either the caller buffer or the static buffer, gets the current PID, formats a candidate name under `P_tmpdir`, and loops until `fopen(candidate, "r")` fails, incrementing `tmpnam_counter` whenever the candidate already exists. It returns the chosen path string without creating the file.

## Dependencies
Includes `stdio.h` and depends on `getpid`, `sprintf`, and `fopen`.

## Integration Points
This is strictly a compatibility fallback for legacy code that still uses `tmpnam`.

## Risks
The source comment correctly calls out the security problem: there is a race between name generation and file creation. The static buffer also makes the API non-reentrant when `s == NULL`.

## Test/Build Signals
There are no tests in the provided set. The strong build-time signal is actually the warning in the documentation telling new code to prefer `mkstemp`.
