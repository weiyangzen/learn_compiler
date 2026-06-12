# Research: sources/gcc/libgfortran/runtime/select.c

## Purpose
Instantiates string-selection helpers for default character and 4-byte character kinds by including a shared implementation template twice with different macros.

## Important APIs/data structures
- Defines `CHARTYPE` and `SUFFIX(x)` around `#include "select_inc.c"`.
- Produces at least two exported function families: `select_string(...)` for `char` and `select_string_char4(...)` for `gfc_char4_t`.
- Shared table type comes from the included template as a per-instantiation `select_struct`.

## Control flow
- There is no runtime logic in this file itself; all behavior comes from preprocessor-based template instantiation.
- The first include generates default-character helpers, the second generates char4-suffixed helpers.

## Dependencies
- Includes `libgfortran.h`.
- Depends entirely on `select_inc.c` as a template implementation.

## Integration points
- Used by compiler-generated code implementing `SELECT CASE`-style dispatch on character selectors.
- Keeps both character kinds behaviorally aligned by sharing a single implementation body.

## Risks
- Template-by-include patterns are fragile if `select_inc.c` starts depending on more surrounding macro state.
- Any bug in the included implementation affects both generated variants.

## Test/build signals
- Character-select tests should cover both default character and kind-4 selectors.
- Build coverage should catch macro/template regressions because the file has no independent logic.
