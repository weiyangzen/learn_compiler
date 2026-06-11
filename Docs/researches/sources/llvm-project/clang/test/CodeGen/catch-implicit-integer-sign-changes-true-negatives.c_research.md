# Research: sources/llvm-project/clang/test/CodeGen/catch-implicit-integer-sign-changes-true-negatives.c

Source group: `group-005760-ee3a5b473ffb`
Grouped report: `Docs/researches/groups/group-005760-ee3a5b473ffb_research.md`

## `sources/llvm-project/clang/test/CodeGen/catch-implicit-integer-sign-changes-true-negatives.c`
- Purpose: regression suite for cases that must not be diagnosed by `-fsanitize=implicit-integer-sign-change`.
- Important symbols/configuration: `RUN:` lines execute with and without sanitizer and globally assert no handler calls, except `ignorelist_0` which deliberately documents that `no_sanitize("undefined")` is not sufficient for this sanitizer family. The file covers `no_sanitize` variants, explicit casts, `_Bool` conversions, explicit pointer-to-int casts, floating-point-to-int conversions, typedef sugar, and enum-to-int flow.
- Dependencies/integration role: this file guards the sanitizer’s boundaries rather than its positive matching logic. It ensures the check stays scoped to implicit integer sign changes and respects sanitizer group controls.
- Risks: several examples depend on language-front-end semantics rather than explicit IR checks, so they are less precise about where behavior comes from. The pointer-to-int examples are explicit casts only; they do not test any implicit pointer/integer path.
- Study notes: the most important distinction is “implicit vs explicit”. Explicit sign-changing integer casts are intentionally ignored here. So are conversions to `_Bool`, floating-point-to-integer conversions, and the enum example. Sanitizer-group behavior is also visible: `integer`, `implicit-conversion`, and the exact sanitizer name suppress checks, while `undefined` alone does not.
