# Research: sources/gcc/libiberty/ldirname.c

## Purpose
Builds a dirname-style string companion to `lbasename`, returning a newly allocated prefix up to the final directory separator.

## Important APIs/Data Structures
Exports `ldirname`, with generated helpers `dos_ldirname` and `unix_ldirname`. The implementation is macro-generated from `LDIRNAME`.

## Control Flow
Each helper calls the matching `*_lbasename` to locate the final component, allocates a result buffer, trims one trailing separator if present before the basename, copies the directory prefix, and NUL-terminates it.

## Dependencies
Depends on `lbasename` semantics, `filenames.h`, `safe-ctype.h`, `malloc`, and `memcpy`.

## Integration Points
This is a small path utility for code that needs a dirname result without depending on libc `dirname`, which often mutates inputs or returns static buffers.

## Risks
The function returns an empty string when no separator exists, which differs from some libc `dirname` variants. Allocation failure returns `NULL`, so callers must handle ownership and failure explicitly.

## Test/Build Signals
No local tests are present. Validation should focus on edge cases like empty paths, trailing separators, and DOS drive syntax.
