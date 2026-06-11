# Research: sources/llvm-project/clang/test/Parser/static_assert.c

Source group: `group-006021-96852bca899e`
Grouped report: `Docs/researches/groups/group-006021-96852bca899e_research.md`

## `sources/llvm-project/clang/test/Parser/static_assert.c`
- Purpose: cross-language, cross-standard diagnostics for `static_assert` / `_Static_assert`, especially the no-message form.
- Key details: C mode optionally tests C++ spelling under `TEST_SPELLING`; `_Static_assert(1, "")` is an extension in older modes; `_Static_assert(1)` triggers extension or compatibility warnings depending on C99/C17/C2x/C++98/C++17 and MS compatibility.
- Integration/risk/study notes: diagnostic matrix file rather than syntax complexity; useful for standard-version policy.
