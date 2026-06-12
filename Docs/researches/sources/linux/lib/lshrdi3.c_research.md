# Research: sources/linux/lib/lshrdi3.c

## Purpose
This file supplies the libgcc-compatible `__lshrdi3` helper for logical right shift of a 64-bit integer on targets that need compiler runtime support.

## Important APIs/Data Structures
- `long long notrace __lshrdi3(long long u, word_type b)` is the exported helper.
- `DWunion` from `<linux/libgcc.h>` lets the code access high and low words of a double-word value.
- `W_TYPE_SIZE` controls word-size-specific shift splitting.
- `EXPORT_SYMBOL(__lshrdi3)` makes the helper available to modules or compiler-generated references.

## Control Flow
- The function loads the input into a double-word union.
- If the shift is at least one machine word, the high word is shifted into the low word and high becomes zero.
- Otherwise the low word receives a cross-word shift from high and low, and high is shifted right.
- The recombined double word is returned.

## Dependencies
- Includes Linux module and libgcc compatibility headers.
- Depends on compiler/runtime type definitions for `word_type`, `DWunion`, and `W_TYPE_SIZE`.

## Integration Points
- Used as a compiler support routine when generated kernel code needs 64-bit logical shifts that the target cannot inline directly.
- Exports a standard libgcc symbol name expected by toolchains.

## Risks
- This helper must match compiler ABI exactly; signature or semantics changes can break generated code.
- Logical right shift of signed `long long` input is implemented through unsigned word fields, so the union definitions must be correct.
- Marking `notrace` avoids tracing recursion in low-level runtime code.

## Test/Build Signals
- Build signal: unresolved `__lshrdi3` references disappear on architectures needing it.
- Runtime signal: compiler-generated 64-bit unsigned right shifts produce correct results for 0, sub-word, word, and cross-word shift counts.
