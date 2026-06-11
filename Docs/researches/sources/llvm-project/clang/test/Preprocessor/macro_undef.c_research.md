# Research: sources/llvm-project/clang/test/Preprocessor/macro_undef.c

Source group: `group-006027-01c34e4e47d1`
Grouped report: `Docs/researches/groups/group-006027-01c34e4e47d1_research.md`

## `sources/llvm-project/clang/test/Preprocessor/macro_undef.c`
Purpose: checks `-undef` suppresses builtin predefined macros while retaining explicit `-D` definitions. Important config is `-dM -undef -Dfoo=1`. Integration role: verifies `__clang__` disappears and `foo` remains in dumped macros. Study note: this is a command-line predefines behavior test.
