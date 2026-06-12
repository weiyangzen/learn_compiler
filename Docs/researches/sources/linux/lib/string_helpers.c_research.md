# Research: sources/linux/lib/string_helpers.c

## Purpose
`string_helpers.c` contains higher-level string formatting, escaping, parsing, allocation, matching, trimming, and fortify-report helpers that do not belong in the raw string primitive layer.

## Important APIs/Data Structures
- Size formatting and parsing APIs: `string_get_size()`, `parse_int_array()`, and `parse_int_array_user()`.
- Escape APIs: `string_unescape()` and `string_escape_mem()`, backed by class-specific escape/unescape helpers.
- Allocation helpers: `kstrdup_quotable()`, `kstrdup_quotable_cmdline()`, `kstrdup_quotable_file()`, `kstrdup_and_replace()`, `kasprintf_strarray()`, `kfree_strarray()`, and `devm_kasprintf_strarray()`.
- Matching/trimming helpers: `skip_spaces()`, `strim()`, `sysfs_streq()`, `match_string()`, `__sysfs_match_string()`, `strreplace()`, and `memcpy_and_pad()`.
- Fortify hooks under `CONFIG_FORTIFY_SOURCE`: overflow placeholders, `__fortify_report()`, and `__fortify_panic()`.

## Control Flow
`string_get_size()` reduces size and block size logarithmically to avoid 64-bit overflow, applies three-significant-figure rounding, and formats units. The unescape path scans a NUL-terminated string and consumes backslash sequences according to flags. The escape path scans fixed-size memory and applies dictionary, printable/ascii, special, null, octal, and hex rules in priority order while counting the full output length even if the destination is too small. Allocation helpers first compute escaped length, allocate, then fill and terminate. Matching helpers perform bounded array scans until match, NULL entry, or count exhaustion.

## Dependencies
The file depends on ctype, hex helpers, math64 division, slab/devres allocation, task command-line and file-path helpers, KUnit headers for bug infrastructure, string primitives, and fortify metadata macros.

## Integration Points
Sysfs parsing, logging, device naming, command-line reporting, and fortified string/memory wrappers use these helpers. `sys_info.c` uses `match_string()` to parse diagnostic mask names.

## Risks
Escaping semantics depend on flag priority; combining `ESCAPE_HEX`, `ESCAPE_OCTAL`, dictionary filtering, and `ESCAPE_APPEND` can surprise callers. `string_unescape()` always NUL-terminates the destination and uses `size == 0` as unlimited, so callers must pass valid storage. This source snapshot includes an apparent duplicated `unescape_special()` signature line, which is a build-risk artifact if not removed upstream.

## Test/Build Signals
Build coverage should include `CONFIG_FORTIFY_SOURCE` and devres users. Runtime tests should cover every escape/unescape flag combination, truncation length accounting, sysfs newline equivalence, string array allocation failure unwind, and fortify warnings. No direct selftest is listed here.
