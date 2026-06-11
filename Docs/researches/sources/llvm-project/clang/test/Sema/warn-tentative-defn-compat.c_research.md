# Research: sources/llvm-project/clang/test/Sema/warn-tentative-defn-compat.c

Source group: `group-006060-b3a6baba302d`
Grouped report: `Docs/researches/groups/group-006060-b3a6baba302d_research.md`

## `sources/llvm-project/clang/test/Sema/warn-tentative-defn-compat.c`
Checks C tentative definitions that are valid in C but incompatible with C++ redefinition rules. Multiple runs distinguish warning behavior under `-Wtentative-definition-compat` / `-Wc++-compat` from hard C++ errors. This is a language-compatibility regression around duplicate declarations and definitions.
