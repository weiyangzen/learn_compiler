# Research: sources/gcc/libiberty/filename_cmp.c

## Purpose
Implements filename comparison, hashing, and equality helpers that respect host filesystem case and separator rules better than raw `strcmp`.

## Important APIs/Data Structures
Key APIs are `filename_cmp`, `filename_ncmp`, `filename_hash`, `filename_eq`, and `canonical_filename_eq`. The hash/equality helpers are designed to pair with `hashtab.c`.

## Control Flow
Comparison routines either delegate to `strcmp`/`strncmp` or normalize characters one-by-one, folding case and slash style depending on filesystem macros. `canonical_filename_eq` first resolves both paths with `lrealpath`, then compares the canonicalized strings and frees the temporary buffers.

## Dependencies
Depends on `filenames.h`, `safe-ctype.h`, `libiberty.h`, and the `lrealpath` helper. It also uses `hashval_t` so it can integrate directly with libiberty hash tables.

## Integration Points
This file is a bridge between generic containers and platform-sensitive path semantics. It is especially relevant for caches keyed by filenames.

## Risks
`filename_cmp` does not canonicalize paths, so syntactically different paths to the same file still compare unequal unless callers use `canonical_filename_eq`. Case folding is ASCII-style via `safe-ctype`, not locale-aware.

## Test/Build Signals
Behavior changes materially with `HAVE_DOS_BASED_FILE_SYSTEM` and `HAVE_CASE_INSENSITIVE_FILE_SYSTEM`. Good coverage needs platform-specific tests for separator and case normalization.
