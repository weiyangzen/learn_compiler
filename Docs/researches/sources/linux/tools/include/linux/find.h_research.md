# Research: sources/linux/tools/include/linux/find.h

## Purpose
Provides find-first and find-next bit search APIs with small-constant fast paths.

## Important APIs/data structures
Declarations for `_find_next_bit`, `_find_next_and_bit`, `_find_next_zero_bit`, `_find_first_bit`, `_find_first_and_bit`, `_find_first_zero_bit`, and inline public wrappers `find_next_bit`, `find_next_and_bit`, `find_next_zero_bit`, `find_first_bit`, `find_first_and_bit`, `find_first_zero_bit`.

## Control flow
For positive constant sizes no larger than one word, wrappers mask the first word and use `__ffs` or `ffz`. Otherwise they delegate to external scanning implementations.

## Dependencies
Can only be included directly through `linux/bitmap.h`; includes `linux/bitops.h` and uses `small_const_nbits`, `GENMASK`, and branch prediction.

## Integration points
Bitmap iteration macros and bitmap operations use these search helpers.

## Risks
Direct inclusion triggers a preprocessor error. External `_find_*` functions must be linked for non-small cases.

## Test/build signals
Bitmap/find tests should cover offsets, zero-size boundaries, first-word fast paths, and multiword fallback paths.
