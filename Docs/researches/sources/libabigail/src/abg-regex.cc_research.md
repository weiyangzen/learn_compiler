# Research: sources/libabigail/src/abg-regex.cc

Source group: `group-004738-1f5c6ac5f8eb`
Grouped report: `Docs/researches/groups/group-004738-1f5c6ac5f8eb_research.md`

## `sources/libabigail/src/abg-regex.cc`

Purpose: small utility layer around POSIX regex for libabigail, plus `shared_ptr` helpers and string-to-regex generation.

Important symbols/configuration:
- `sptr_utils::build_sptr<regex_t>(regex_t*)` and `sptr_utils::build_sptr<regex_t>()` specialize shared-pointer creation for `regex_t` with `regex::regex_t_deleter`.
- `regex::escape` stream operator emits a regex-escaped version of a string by prefixing special characters.
- `regex::generate_from_strings` builds a membership regex of the form `^(a|b|c)$`, escaping each input string.
- `regex::compile` wraps `regcomp(..., REG_EXTENDED)` and returns `nullptr` on failure.
- `regex::match` wraps `regexec` and returns `true` on success.

Dependencies:
- Depends on `abg-regex.h` for public regex types/helpers and `abg-sptr-utils.h` for smart-pointer utilities.
- Uses POSIX regex APIs (`regex_t`, `regcomp`, `regexec`) rather than C++ `<regex>`.

Integration role:
- Provides the low-level regex primitives likely used elsewhere in suppression matching, filtering, and name-pattern handling across libabigail.
- `generate_from_strings` is especially useful for turning exact-name sets into one compiled regex.

Risks:
- `match` assumes the compiled regex pointer is non-null; callers must check `compile` success first.
- `generate_from_strings` can create large alternation regexes for large input sets, which may affect compile/runtime cost.
- Escaping is deliberate but minimal; behavior follows POSIX extended regex assumptions.

Study notes:
- This file is intentionally narrow: memory-management glue plus a small regex convenience API.
- The “no match” sentinel pattern in `generate_from_strings` is `^_^`, chosen because it should not match normal strings under the expected regex mode.
