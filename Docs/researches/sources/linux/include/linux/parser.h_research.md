# Research: sources/linux/include/linux/parser.h

## Purpose
Declares the generic string option parser used primarily by filesystem mount/configuration argument parsing and other simple `option=value` parsers.

## Important APIs/Data Structures
`struct match_token` maps an integer token to a pattern string, and `match_table_t` is an array of those mappings. `substring_t` points to matched argument spans. `MAX_OPT_ARGS` limits pattern captures to three. APIs include `match_token()`, numeric converters (`match_int()`, `match_uint()`, `match_u64()`, `match_octal()`, `match_hex()`), `match_wildcard()`, `match_strlcpy()`, and `match_strdup()`.

## Control Flow
Callers pass a mutable input string and a match table to `match_token()`, which returns the associated token and fills substring captures. Callers then convert or copy captured substrings with the helper functions.

## Dependencies
The header relies on basic kernel scalar types such as `u64`, `bool`, and `size_t`, normally available via surrounding kernel includes.

## Integration Points
Filesystem parsers can define enum tokens and match tables, then switch on the returned token to configure mount options or reject invalid input.

## Risks
The input string is non-const, so parser implementations may modify it. Capture count is fixed at three; patterns requiring more arguments need a different parser. Callers must validate conversion errors.

## Test/Build Signals
Build signals include users defining `match_table_t` with expected token enums. Runtime tests should cover wildcard matching, numeric base conversion, missing arguments, and bounded copy behavior.
