# Research: sources/gcc/libgfortran/intrinsics/selected_char_kind.c

## Purpose
Implements `SELECTED_CHAR_KIND` by mapping recognized character-set names to the runtime’s supported Fortran character kinds.

## Important APIs and Data Structures
- `selected_char_kind(gfc_charlen_type name_len, char *name)`: exported function returning a 4-byte integer kind code.
- `fstrlen(...)`: trims trailing blanks from the Fortran CHARACTER argument before comparison.

## Control Flow
The function computes the significant input length, then performs case-insensitive comparisons against `"ascii"`, `"default"`, and `"iso_10646"`. It returns kind `1` for ASCII/default, kind `4` for ISO 10646, and `-1` for unknown names.

## Dependencies
- `libgfortran.h` for `fstrlen`, types, and export macros.
- `<strings.h>` for `strncasecmp`.

## Integration Points
This is a frontend/runtime contract point for a standard inquiry intrinsic. The returned constants must match the character kind numbering used elsewhere in libgfortran and the compiler frontend.

## Risks
- Supported names are hard-coded and minimal; any target-specific extension must be implemented elsewhere.
- Case-insensitive matching is locale-sensitive in principle, though `strncasecmp` is commonly sufficient for ASCII tokens used here.

## Test/Build Signals
The implementation is deterministic and small. Validation should cover trailing blanks, mixed-case inputs, unsupported names, and consistency with other runtime character-kind handling.
