# Research: sources/gcc/libiberty/fdmatch.c

## Purpose
Checks whether two open file descriptors refer to the same underlying file object.

## Important APIs/Data Structures
Exports one function, `fdmatch(int fd1, int fd2)`. It compares two `struct stat` snapshots using `st_dev` and `st_ino`.

## Control Flow
The function calls `fstat` on both descriptors and returns `1` only if both calls succeed and both device/inode pairs match; otherwise it returns `0`.

## Dependencies
Uses `sys/stat.h`, `sys/types.h`, and libiberty headers for declarations only. There are no dynamic allocations or helper structures.

## Integration Points
Useful for tooling that receives an inherited descriptor and wants to confirm it matches a named file opened separately.

## Risks
The comparison model assumes device/inode identity is meaningful on the host filesystem; unusual network or synthetic filesystems may not behave as expected. Errors are collapsed into plain non-match results.

## Test/Build Signals
This is a tiny portability helper with no local tests. Build success mainly depends on `fstat` and `struct stat` semantics on the target platform.
