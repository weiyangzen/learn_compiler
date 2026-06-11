# Research: sources/llvm-project/clang/test/CodeGen/packed-stack.c

Source group: `group-005772-78372921834f`
Grouped report: `Docs/researches/groups/group-005772-78372921834f_research.md`

## `sources/llvm-project/clang/test/CodeGen/packed-stack.c`
Purpose: checks target support for `-mpacked-stack`: accepted on s390x with a function attribute, rejected on x86_64.  
Important symbols/configuration: trivial `foo`, `CHECK` for `"packed-stack"` attribute, `X86` diagnostic check.  
Dependencies/integration: target option validation and function attribute emission.  
Risks/study notes: target-policy test only.
