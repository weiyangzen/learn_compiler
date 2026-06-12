# Research: sources/gcc/libiberty/basename.c

## Purpose
This file provides a portable `basename` implementation that returns a pointer to the final path component of a string. It handles both Unix and DOS-style directory separators without allocating memory.

## Important APIs/data structures
- `basename(const char *name)` is the exported function.
- `IS_DIR_SEPARATOR` abstracts whether one or two separator characters are valid.
- On DOS-like hosts, `HAVE_DOS_BASED_FILE_SYSTEM` logic strips an initial drive prefix such as `C:`.

## Control flow
The function optionally skips a leading drive designator, then scans the string from left to right while tracking the character after the most recent directory separator in `base`. After the scan ends, it returns `base` cast to non-const. No copies are made and the original string is not modified.

## Dependencies
- Uses `config.h`, `ansidecl.h`, `libiberty.h`, and `safe-ctype.h`.
- Relies on `ISALPHA` from `safe-ctype.h` for DOS drive detection.
- Path separator behavior is compile-time controlled by platform macros.

## Integration points
- `Makefile.in` lists `basename.o` under `CONFIGURED_OFILES`, so it is a compatibility replacement selected when needed.
- Other filename utilities in `libiberty` can use this low-level helper when libc path handling is missing or inconsistent.

## Risks
- The file explicitly documents undefined behavior when the pathname ends in a separator.
- Returning a non-const pointer into the original string matches historical APIs but can invite accidental mutation.
- It does not normalize repeated separators or special path components like `.` and `..`.

## Test/build signals
- `Makefile.in` has an explicit dependency rule for `basename.o` including `safe-ctype.h`.
- Platform-specific separator logic is a signal that this routine is part of the portability surface rather than a GNU-only convenience.
