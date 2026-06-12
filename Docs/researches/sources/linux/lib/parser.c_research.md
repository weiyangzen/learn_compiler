# Research: sources/linux/lib/parser.c

## Purpose
`parser.c` implements simple token, number, wildcard, and substring helpers used for mount options and similar kernel string parsing.

## Important APIs/Data Structures
- `match_token()` matches a string against a sentinel-terminated `match_table_t`.
- `substring_t` ranges capture matched argument spans.
- Numeric helpers include `match_int()`, `match_uint()`, `match_u64()`, `match_octal()`, and `match_hex()`.
- Utility exports include `match_wildcard()`, `match_strlcpy()`, and `match_strdup()`.

## Control Flow
`match_token()` scans table entries until `match_one()` succeeds. `match_one()` walks literal pattern text and `%` conversions, filling substring arguments for `%s`, `%d`, `%u`, `%o`, and `%x`. Numeric helpers copy the substring into a fixed buffer and use `simple_strtol()`, `kstrtouint()`, or `kstrtoull()`. Wildcard matching uses iterative backtracking around `*` and `?`.

## Dependencies
The code depends on ctype helpers, kernel string/memory helpers, kstrtox conversion, slab allocation for duplication, and parser type definitions from `linux/parser.h`.

## Integration Points
Filesystem and subsystem option parsers use the token and substring helpers to decode comma-separated option strings and convert arguments into typed values.

## Risks
Pattern matching is intentionally simple and stops at `MAX_OPT_ARGS`. Numeric conversion rejects substrings that exceed `NUMBER_BUF_LEN`, so extremely long but otherwise valid numbers return `-ERANGE`. `match_token()` relies on a terminating NULL pattern; missing the sentinel can walk out of the table.

## Test/Build Signals
Tests should include literal tokens, escaped percent signs, each numeric base, empty `%s` rejection, argument count overflow, wildcard backtracking, substring truncation, and allocation failure paths for `match_strdup()`.

