# Research: sources/llvm-project/clang/test/SemaCXX/unknown-type-name.cpp

Source group: `group-006080-1283b40a7db3`
Grouped report: `Docs/researches/groups/group-006080-1283b40a7db3_research.md`

## `sources/llvm-project/clang/test/SemaCXX/unknown-type-name.cpp`
- Purpose: tests unknown-type diagnostics and missing-`typename` recovery in many declaration contexts.
- Important symbols/config: early namespace alias/type/member confusion around `foo::bar`; many templates with dependent `T::type` positions; bad parameter declarations and dependent member definitions.
- Dependencies/integration: parser/Sema cooperation for deciding whether tokens form a type-id or declarator, plus typo correction (`doulbe`), and `typename` requirement diagnostics.
- Risks/study notes: this file is valuable when changing dependent-name parsing. Several cases intentionally recover as variable templates or malformed declarations, so both primary error and recovery quality matter.
