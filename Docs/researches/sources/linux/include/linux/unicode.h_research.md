# Research: sources/linux/include/linux/unicode.h

## Purpose
This header declares the kernel UTF-8 normalization, validation, comparison, casefolding, and Unicode table loading interface.

## Important APIs/Data Structures
`UNICODE_AGE`, version extractors, `UTF8_LATEST`, `enum utf8_normalization`, and `struct unicode_map` are central. APIs include `utf8_validate`, `utf8_strncmp`, `utf8_strncasecmp`, `utf8_strncasecmp_folded`, `utf8_normalize`, `utf8_casefold`, `utf8_casefold_hash`, `utf8_load`, `utf8_unload`, and `utf8_parse_version`.

## Control Flow
Callers load a Unicode map for a version, then validate or transform `qstr` names using either NFDI or NFDICF normalization forms. Hashing can casefold in place for name lookup.

## Dependencies
It depends on init annotations, dcache `qstr`, and opaque UTF-8 data tables.

## Integration Points
Filesystems with Unicode-aware name handling integrate here for normalized comparisons and case-insensitive lookup.

## Risks
Version mismatches can change comparison behavior. Destination buffers for normalize/casefold must be sized correctly, and hash mutation must align with filesystem lookup rules.

## Test/Build Signals
Signals include Unicode table builds, filesystem casefold tests, invalid UTF-8 rejection, and version parsing tests.
