# Research: sources/libabigail/include/abg-regex.h

Source group: `group-004732-9d30ba02a72a`
Grouped report: `Docs/researches/groups/group-004732-9d30ba02a72a_research.md`

## `sources/libabigail/include/abg-regex.h`
- Purpose: small wrapper layer around POSIX `regex_t` with RAII, generation, and matching helpers.
- Important symbols:
  - `regex_t_sptr`, `regex_t_deleter`
  - `escape` helper for regex-safe stream output
  - `generate_from_strings`
  - `compile`, `match`
  - `sptr_utils::build_sptr<regex_t>` specializations
- Dependencies: POSIX `<regex.h>`, STL strings/vectors, `abg-sptr-utils.h`.
- Integration role: utility for suppression matching and name/type filtering elsewhere in libabigail.
- Risks:
  - POSIX regex semantics differ from C++ `std::regex`; callers need to know the underlying engine expectations.
  - Error-reporting surface is minimal in this header; failures likely appear as null/false at call sites.
- Study notes: lightweight utility only; the key design choice is wrapping `regex_t` in shared ownership with proper `regfree` cleanup.
