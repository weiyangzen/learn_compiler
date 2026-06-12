# Research: sources/gcc/libiberty/lbasename.c

## Purpose
Provides a libiberty-owned basename helper that avoids libc-specific quirks and always returns a pointer inside the original string.

## Important APIs/Data Structures
Exports `lbasename`, plus platform-specific helpers `unix_lbasename` and `dos_lbasename`. There are no custom data structures.

## Control Flow
The Unix and DOS variants scan the string and remember the character after the last recognized directory separator; the DOS version also skips a leading drive specifier. `lbasename` dispatches based on filesystem macros.

## Dependencies
Depends on `filenames.h`, `safe-ctype.h`, and libiberty headers for platform separator macros.

## Integration Points
Used by other path utilities such as `make-relative-prefix` and `ldirname`, and generally anywhere the project wants predictable basename semantics.

## Risks
The function is purely syntactic and does not normalize repeated separators or special path forms beyond the configured separator rules. Behavior varies with `HAVE_DOS_BASED_FILE_SYSTEM`.

## Test/Build Signals
No self-tests are included. Cross-platform path cases are the meaningful validation surface.
