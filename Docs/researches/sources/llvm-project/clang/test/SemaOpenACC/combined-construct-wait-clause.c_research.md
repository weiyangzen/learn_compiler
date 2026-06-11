# Research: sources/llvm-project/clang/test/SemaOpenACC/combined-construct-wait-clause.c

Source group: `group-006087-918c5576f2c6`
Grouped report: `Docs/researches/groups/group-006087-918c5576f2c6_research.md`

## `sources/llvm-project/clang/test/SemaOpenACC/combined-construct-wait-clause.c`
Purpose: C semantic validation for `wait` expressions and syntax on combined loops. Important symbols/config: valid bare and tagged waits, `NotConvertible`, array operands, `devnum` plus queue lists, and invalid standalone `loop` use. Dependencies/integration: tests integer-type requirements for both devnum and queue expressions, multi-clause parsing, and tag-specific grammar. Risks/study notes: distinguishes queue-list typing from general clause syntax; useful when debugging parser/Sema split for `wait`.
