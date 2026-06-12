# Research: sources/gcc/libstdc++-v3/config/os/hpux/ctype_inline.h

## Purpose
Inlines HP-UX narrow `ctype<char>` classification directly through the configured table.

## Important APIs/Data Structures
- Defines `is`, `is(range, mask*)`, `scan_is`, and `scan_not` as direct `_M_table` lookups.

## Control Flow
- No fallback path exists.

## Dependencies
- Depends on the table installed by `ctype_configure_char.cc` and the masks from `ctype_base.h`.

## Integration Points
- This is the narrow hot path on HP-UX.

## Risks
- Any issue with `__SB_masks` propagates immediately to runtime classification.

## Test/Build Signals
- Parser and scan tests cover most of the effective behavior.
