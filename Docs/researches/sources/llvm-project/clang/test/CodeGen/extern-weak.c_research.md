# Research: sources/llvm-project/clang/test/CodeGen/extern-weak.c

Source group: `group-005766-8fbf96395fc4`
Grouped report: `Docs/researches/groups/group-005766-8fbf96395fc4_research.md`

## `sources/llvm-project/clang/test/CodeGen/extern-weak.c`
Purpose: confirms weak/weak_import functions emit `extern_weak` and remain backend-compilable. Symbol `foo` varies by platform macro, and `bar` calls it; integration role is linkage lowering.
