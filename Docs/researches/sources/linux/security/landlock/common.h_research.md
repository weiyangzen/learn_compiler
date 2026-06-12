# Research: sources/linux/security/landlock/common.h

## Purpose
Provides small shared Landlock constants and helpers for naming and bit-index conversion.

## Important APIs and Data Structures
- `LANDLOCK_NAME` is the LSM name string `"landlock"`.
- `pr_fmt(fmt)` prefixes Landlock log messages with the LSM name.
- `BIT_INDEX(bit)` maps a single-bit mask to its zero-based index using `HWEIGHT(bit - 1)`.

## Control Flow
Files include this header to standardize logging prefixes and convert sparse UAPI access-bit values to array indices.

## Dependencies
Requires users of `BIT_INDEX()` to pass a single-bit mask. The actual hweight macro is supplied by included kernel headers in the including file.

## Integration Points
Used by access-string tables, ID tests, setup logging, and other Landlock files needing the canonical LSM name.

## Risks
`BIT_INDEX()` is not a general bit-scan helper; passing zero or multi-bit values would produce misleading indices. `pr_fmt` undefines any previous definition in this include context.

## Test/Build Signals
Compile-time use in array initializers validates normal access-right inputs. Logging should show the `landlock:` prefix.
