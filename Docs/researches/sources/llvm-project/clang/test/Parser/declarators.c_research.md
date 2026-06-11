# Research: sources/llvm-project/clang/test/Parser/declarators.c

Source group: `group-006021-96852bca899e`
Grouped report: `Docs/researches/groups/group-006021-96852bca899e_research.md`

## `sources/llvm-project/clang/test/Parser/declarators.c`
- Purpose: broad C declarator parser recovery test covering arrays, functions, K&R forms, tagged types, enums, implicit `int`, and malformed top-level/member declarations.
- Key details: exercises VLAs, parameter arrays with qualifiers, impossible return types, duplicate K&R parameters, bad enum/member syntax, missing semicolons, tag-name misuse (`xyz`, `myenum`), and multiple historical PR regressions. Many locals intentionally verify that name lookup and recovery continue after earlier parse failures.
- Integration/risk/study notes: this is a core parser stress file for C declarator grammar. Study how diagnostics preserve later symbol usability (`a`, `test14a`, enums) instead of cascading into unrelated failures.
