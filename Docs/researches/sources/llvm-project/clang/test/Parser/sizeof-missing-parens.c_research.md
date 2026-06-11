# Research: sources/llvm-project/clang/test/Parser/sizeof-missing-parens.c

Source group: `group-006021-96852bca899e`
Grouped report: `Docs/researches/groups/group-006021-96852bca899e_research.md`

## `sources/llvm-project/clang/test/Parser/sizeof-missing-parens.c`
- Purpose: ensures `sizeof int` in call arguments is diagnosed consistently, including through a macro.
- Key details: direct `Foo(sizeof int);` and macro-expanded `Bar(sizeof int);` both require parentheses around the type name.
- Integration/risk/study notes: small parser + macro expansion consistency check.
