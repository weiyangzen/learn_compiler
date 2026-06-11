# Research: sources/llvm-project/clang/test/PCH/format-strings.c

Source group: `group-006018-3f292ff1ab60`
Grouped report: `Docs/researches/groups/group-006018-3f292ff1ab60_research.md`

## `sources/llvm-project/clang/test/PCH/format-strings.c`
Purpose: checks macros building format strings remain usable through PCH with command-line macro substitution. Important symbols are `printf`, macro `LOG`, `FOOBAR`, and `foo()` calling `LOG`. Dependencies/integration: macro expansion stored/replayed around string literal concatenation. Risk/study note: format correctness is incidental; the preprocessor path is the target.
