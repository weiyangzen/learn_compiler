# Research: sources/gcc/libiberty/unlink-if-ordinary.c

## Purpose
Implements a safety wrapper that only unlinks regular files or symlinks, avoiding accidental removal attempts on device nodes or other special files.

## Important APIs/Data Structures
Sole API: `int unlink_if_ordinary (const char *name)`. The main local data structure is a `struct stat` populated by `lstat`.

## Control Flow
The function calls `lstat(name, &st)`, checks whether the result is a regular file or a symlink, and calls `unlink` only in that case. Otherwise it returns `1` without unlinking anything. On hosts without `S_ISLNK`, a compatibility macro maps symlink checks to either `S_IFLNK` logic or always false.

## Dependencies
Includes `config.h`, `sys/types.h`, optional `unistd.h`, optional `sys/stat.h`, and `libiberty.h`.

## Integration Points
Useful in temp-file cleanup and replacement flows where callers want a best-effort delete but do not want to touch special filesystem objects.

## Risks
The implementation returns `1` both when the file is special and when `lstat` itself fails, which is weaker than the comment's promise of a negative value plus `errno` on deletion-related errors. Callers therefore cannot distinguish some failure classes without an additional probe.

## Test/Build Signals
No dedicated tests are present in the provided list. The code is small enough that its behavior has to be inferred directly from the source.
