# Research: sources/llvm-project/clang/test/ExtractAPI/macros.c

Source group: `group-005821-fe87a50a23da`
Grouped report: `Docs/researches/groups/group-005821-fe87a50a23da_research.md`

## `sources/llvm-project/clang/test/ExtractAPI/macros.c`
Detailed shape test for macro symbol serialization. It checks object-like macros, function-like macros, multi-parameter macros, C99 variadics, and GNU variadics, verifying exact `declarationFragments`, parameter rendering, labels, locations, and Objective-C macro kind identifiers. Risk: fragment spelling for variadic syntaxes (`", ...)"`, `"...)")` is highly presentation-specific.
