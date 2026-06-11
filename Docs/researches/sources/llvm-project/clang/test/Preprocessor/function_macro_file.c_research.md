# Research: sources/llvm-project/clang/test/Preprocessor/function_macro_file.c

Source group: `group-006023-feef051617d2`
Grouped report: `Docs/researches/groups/group-006023-feef051617d2_research.md`

## `sources/llvm-project/clang/test/Preprocessor/function_macro_file.c`
Purpose: regression for object-like macro followed by `()` across include boundaries. Important symbols/configuration: includes `function_macro_file.h` where `f` expands from a function-like macro name line; grep for `f`. Dependencies: macro expansion timing after inclusion. Integration role: catches corner cases in function-like macro recognition when macro name token and parens are split across files. Risks: obscure but real lexer/parser interaction. Study notes: header defines `f() x` then emits bare `f`; source provides `()`.
