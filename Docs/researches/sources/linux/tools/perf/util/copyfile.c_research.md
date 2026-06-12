# Research: sources/linux/tools/perf/util/copyfile.c

## Purpose
Provides file-copy helpers, including namespace-aware source access and offset-based copying for symbol/cache files.

## Important APIs/data structures
Exports `copyfile`, `copyfile_mode`, `copyfile_ns`, and `copyfile_offset`. Internal helpers are `slow_copyfile` for zero-size/proc-like files and `copyfile_mode_ns` for atomic temp-file copy.

## Control flow
`copyfile_mode_ns` stats the source inside an optional mount namespace, creates a hidden temp file next to the destination, applies mode, copies either line-by-line for zero-size files or via `mmap`/`pwrite`, then links the temp file into place and unlinks the temp path. `copyfile_offset` maps the source range and writes until all requested bytes are copied.

## Dependencies
Depends on namespace helpers, page size from internal lib, mmap/stat/fcntl/stdio/unistd, and Linux types.

## Integration points
Used where perf copies files out of target namespaces or into caches, commonly around DSOs/build-id artifacts.

## Risks
`copyfile_offset` uses pointer arithmetic on `void *`, a compiler extension. The `munmap` length uses mutated offsets and size, so care is needed around future edits. Destination creation uses `link`, so existing targets fail rather than being overwritten.

## Test/build signals
Test regular files, zero-size proc-like files, interrupted writes, namespace source reads, permissions, existing destination behavior, and page-unaligned offsets.
