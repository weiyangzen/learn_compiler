# Research: sources/llvm-project/clang/test/Preprocessor/feature_tests.c

Source group: `group-006023-feef051617d2`
Grouped report: `Docs/researches/groups/group-006023-feef051617d2_research.md`

## `sources/llvm-project/clang/test/Preprocessor/feature_tests.c`
Purpose: broad test of builtin feature-query macros in C: `__has_feature`, `__has_builtin`, `__is_identifier`, target-specific builtin visibility, and macro-argument non-expansion rules. Important symbols/configuration: checks several builtins/features present or absent, MS-only `__builtin_FUNCSIG`, x86 builtin gating, deferred macro expansion via `HAS_BUILTIN/HAS_FEATURE`. Dependencies: preprocessor builtin query implementation and target builtin registries. Integration role: foundational API contract for feature probing in headers and portable code. Risks: huge surface; any builtin registration change can ripple here. Study notes: the `VERIFY` section is essentially a parser test suite for `__is_identifier`.
