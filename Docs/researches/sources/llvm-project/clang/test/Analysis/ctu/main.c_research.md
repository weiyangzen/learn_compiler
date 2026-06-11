# Research: sources/llvm-project/clang/test/Analysis/ctu/main.c

Source group: `group-005038-4366cf538ddb`
Grouped report: `Docs/researches/groups/group-005038-4366cf538ddb_research.md`

## `sources/llvm-project/clang/test/Analysis/ctu/main.c`
Primary C-side CTU feature test. It imports functions from `Inputs/other.c` to validate globals, enums, asm, macro-originated bugs, implicit function handling, unsupported import diagnostics (`structInProto`), and a switch-without-cases crash regression; dual `newctu`/`oldctu` prefixes compare the newer two-phase design with prior all-inline behavior.
