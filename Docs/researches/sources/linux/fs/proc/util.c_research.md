# Research: sources/linux/fs/proc/util.c

## Purpose
Provides a small procfs utility for parsing numeric directory names.

## Important APIs/data structures
`name_to_int()` converts a `struct qstr` containing decimal digits into an unsigned integer, rejecting invalid names.

## Control flow
The function rejects names longer than `PROC_NUMBUF - 1`, empty strings, non-digits, and values that overflow or wrap the accumulating unsigned integer. It returns the parsed number on success and `~0U` as the invalid sentinel.

## Dependencies
Depends on `internal.h` for `PROC_NUMBUF` and on VFS `qstr` naming.

## Integration points
PID directory lookup code uses this helper to distinguish numeric process or thread directory names from ordinary proc entries.

## Risks
The invalid sentinel can collide with a theoretical maximum unsigned value, so callers must treat `~0U` as reserved. The parser accepts only unsigned decimal without signs or whitespace.

## Test/build signals
Build is covered by procfs. Runtime/unit-style signals include rejection of empty, overlong, nonnumeric, and overflowing names, while normal PID strings parse to their numeric values.
