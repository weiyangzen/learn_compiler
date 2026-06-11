# Research: sources/llvm-project/clang/test/Index/paren-type.c

Source group: `group-005831-0993c43c1d7e`
Grouped report: `Docs/researches/groups/group-005831-0993c43c1d7e_research.md`

## `sources/llvm-project/clang/test/Index/paren-type.c`
Purpose: verify that parenthesized declarators do not distort libclang’s reported type or type declaration. It covers both a plain `int` and a typedef-based declaration.

Important symbols/configuration: `extern int (VariableWithParentheses);`, `typedef int MyTypedef;`, and `extern MyTypedef (VariableWithParentheses2);`. Dependencies are `c-index-test -test-print-type` and `-test-print-type-declaration`. Risk is modest: parsing of parenthesized declarators is standard C, but type-printing code could incorrectly introduce extra canonical info or lose typedef identity.

Study notes: the first variable intentionally should not print a `canonicaltype`, while the second should preserve `typekind=Typedef` and link to `MyTypedef`.
