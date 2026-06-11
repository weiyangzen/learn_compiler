# Research: sources/llvm-project/clang/test/CodeGen/hidden-alias-to-internal-function.c

Source group: `group-005767-51fcee18b3f6`
Grouped report: `Docs/researches/groups/group-005767-51fcee18b3f6_research.md`

## `sources/llvm-project/clang/test/CodeGen/hidden-alias-to-internal-function.c`
Purpose: regression for creating a hidden alias to an internal function without crashing. Symbols are `foo` and alias declaration `bar`; checks expect `@bar = hidden alias ... @foo` and `foo` as `internal`. Dependencies are alias emission and visibility attributes on ELF-like targets. Integration role is linker-visible symbol graph correctness.
