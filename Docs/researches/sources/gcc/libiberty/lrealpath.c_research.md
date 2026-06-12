# Research: sources/gcc/libiberty/lrealpath.c

## Purpose
Supplies a more uniform `realpath`-style API that always returns a heap-allocated path and degrades gracefully when canonicalization fails.

## Important APIs/Data Structures
Exports `lrealpath(const char *filename)`. On Windows it also defines helper routines for full-path and final-path resolution.

## Control Flow
The function tries several strategies in priority order: stack-buffer `realpath` when a compile-time path limit exists, `canonicalize_file_name` when available, `pathconf`-sized `realpath` as a last POSIX-style attempt, and Windows-specific path APIs otherwise. If canonicalization fails in the non-Windows paths, it falls back to returning `strdup(filename)`.

## Dependencies
Depends on `libiberty.h`, `config.h`, `realpath`/`canonicalize_file_name`, `pathconf`, and Windows file/path APIs in native Windows builds.

## Integration Points
Used by higher-level path utilities such as `canonical_filename_eq` and `make-relative-prefix` to compare or relocate files based on canonical paths.

## Risks
Failure fallback to the original string is convenient but can hide canonicalization problems from callers. Platform-specific semantics, especially on Windows around symlinks and path prefixes, are a major maintenance surface.

## Test/Build Signals
No self-test exists. Confidence depends on platform coverage for symlink resolution, missing-file fallback, and Windows path normalization.
