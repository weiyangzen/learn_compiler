# Research: sources/linux/tools/testing/selftests/filesystems/fat/rename_exchange.c

## Purpose
This helper atomically exchanges two paths with `renameat2(..., RENAME_EXCHANGE)` for FAT rename-exchange validation.

## Important APIs/Data Structures
The program uses `renameat2`, `AT_FDCWD`, and the `RENAME_EXCHANGE` flag. It has a small `print_usage()` helper and no custom data structures.

## Control Flow
`main()` requires exactly two path arguments. On bad arguments it prints usage and exits failure. On syscall failure it reports `perror("rename exchange failed")`; otherwise it exits success.

## Dependencies
It depends on `_GNU_SOURCE`, libc exposure of `renameat2`, and kernel support for `RENAME_EXCHANGE` on the target filesystem.

## Integration Points
`run_fat_tests.sh` builds and runs this helper as root against files inside a mounted vfat image, then validates that file contents swapped.

## Risks
The helper intentionally performs no fallback and no filesystem-specific handling; any unsupported filesystem/kernel behavior becomes a hard failure.

## Test/Build Signals
Compilation is controlled by the FAT Makefile. Runtime success is a zero exit status after the two pathnames have been exchanged.
