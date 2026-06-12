# Research: sources/linux/lib/kstrtox.h

## Purpose
This local header declares the internal integer parsing helpers shared by `kstrtox.c` and any closely related in-library tests or helpers.

## Important APIs and Data Structures
- `KSTRTOX_OVERFLOW` is the high-bit flag returned by raw parser functions to indicate overflow.
- `_parse_integer_fixup_radix()` adjusts a string pointer and base for autodetected radix prefixes.
- `_parse_integer_limit()` parses a bounded number of digits.
- `_parse_integer()` parses with an effectively unbounded limit.

## Control Flow
The header has no runtime control flow. It provides include guards and function declarations consumed by the implementation.

## Dependencies
The prototypes use standard kernel integer types and `size_t`, which are supplied by the including translation unit. The header itself does not include other headers.

## Integration Points
`sources/linux/lib/kstrtox.c` includes this header to expose internal helper prototypes before use. Keeping it local avoids presenting these low-level parser functions as the main public API.

## Risks
Because this header declares internal helpers, external use would bypass the safer typed range-checking APIs. The overflow signal is embedded in the return value, so consumers must mask length bits correctly.

## Test/Build Signals
Build validation is simply successful inclusion by `kstrtox.c`. Behavioral signals come from tests or users of the parser implementation, not from the header itself.
