# Research: sources/llvm-project/clang/test/Sema/typeof-use-deprecated.c

Source group: `group-006057-871369dad0fa`
Grouped report: `Docs/researches/groups/group-006057-871369dad0fa_research.md`

## `sources/llvm-project/clang/test/Sema/typeof-use-deprecated.c`
- Purpose: verifies `typeof(...)` use triggers deprecation diagnostics inherited from deprecated types/entities.
- Important symbols/configuration: deprecated struct/union/enum instances `x`, `u`, `e`; deprecated typedefs `bar`, `T`; `typeof` applied at file and function scope.
- Dependencies/integration: `%clang_cc1 -verify`.
- Risks/study notes: diagnostic source matters here: some warnings come from the underlying tag, some from the typedef alias.
