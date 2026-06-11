# Research: sources/llvm-project/clang/test/Sema/type-spec-struct-union.c

Source group: `group-006057-871369dad0fa`
Grouped report: `Docs/researches/groups/group-006057-871369dad0fa_research.md`

## `sources/llvm-project/clang/test/Sema/type-spec-struct-union.c`
- Purpose: tests implicit introduction/scope of `struct`/`union` tags from type specifiers, per C99 6.7.2.3.
- Important symbols/configuration: `S1` with nested anonymous union introducing `struct S2`/`S3`; `test_struct_scope_*` probe scope and incompatibility; `struct S6` and K&R-style `wizbiz_quxPoof` add related lookup coverage.
- Dependencies/integration: `%clang_cc1 -pedantic`; exercises tag scope creation and compatibility.
- Risks/study notes: comments explicitly note a known imperfect implementation for parameter-list tag scope (`struct S4`).
