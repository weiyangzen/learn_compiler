# Research: sources/llvm-project/clang/test/Frontend/fixed_point_not_enabled.c

Source group: `group-005823-282577b468ae`
Grouped report: `Docs/researches/groups/group-005823-282577b468ae_research.md`

## `sources/llvm-project/clang/test/Frontend/fixed_point_not_enabled.c`
- Purpose: verifies that fixed-point keywords and suffixes are rejected when `-ffixed-point` is absent.
- Important symbols: invalid declarations using `_Accum`, `_Fract`, `_Sat`, and bad literals `10k`, `10r`, `10.0k`, `10.0r`.
- Dependencies/config: single `clang_cc1 -verify` run without the feature flag.
- Integration role: protects feature gating and fallback parsing behavior in C mode.
- Risks: parser recovery around `_Sat _Accum` is asserted via two diagnostics on one declaration, so wording/order changes matter.
- Study notes: pairs naturally with `fixed_point_as_variables.c` and `fixed_point_errors.cpp`.
