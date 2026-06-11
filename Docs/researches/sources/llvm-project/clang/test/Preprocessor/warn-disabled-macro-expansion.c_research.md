# Research: sources/llvm-project/clang/test/Preprocessor/warn-disabled-macro-expansion.c

Source group: `group-006029-2ffc6de8778f`
Grouped report: `Docs/researches/groups/group-006029-2ffc6de8778f_research.md`

## `sources/llvm-project/clang/test/Preprocessor/warn-disabled-macro-expansion.c`
Purpose: tests `-Wdisabled-macro-expansion` for recursive/self-referential macros. It distinguishes harmless forms like `p` or `(z)(x)` from warning-worthy expansions such as mutual recursion, function-like recursion through expansion, and macro-as-argument recursion. Important symbols are `a/b`, `g`, `h/i`, `c`, `y`, and `z`. Study note: this is about warning policy, not whether expansion terminates via standard macro disabling rules.
