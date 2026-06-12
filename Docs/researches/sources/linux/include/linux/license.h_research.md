# Research: sources/linux/include/linux/license.h

## Purpose
`license.h` provides the kernel helper that determines whether a module license string is GPL-compatible.

## Important APIs/Data Structures
The only API is `license_is_gpl_compatible(const char *license)`. It returns true for exact strings: `GPL`, `GPL v2`, `GPL and additional rights`, `Dual BSD/GPL`, `Dual MIT/GPL`, and `Dual MPL/GPL`.

## Control Flow
The inline helper performs a chain of `strcmp()` equality checks and returns the boolean OR of those matches.

## Dependencies
The file uses `strcmp()` but does not include `linux/string.h`, so callers must include it through surrounding module/license infrastructure.

## Integration Points
Module loading and exported-symbol access checks use GPL-compatible license classification to decide whether GPL-only symbols may be used and whether tainting applies.

## Risks
The matching is exact and case-sensitive; spelling differences are not accepted. Adding new compatible license strings requires careful policy review. Missing direct string include can create include-order fragility in isolated use.

## Test/Build Signals
Build signals come from module loader users. Runtime tests should cover accepted strings, rejected proprietary strings, empty strings, and near-miss spelling/case variants.
