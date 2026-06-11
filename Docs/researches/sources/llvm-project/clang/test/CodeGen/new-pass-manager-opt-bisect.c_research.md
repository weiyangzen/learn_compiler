# Research: sources/llvm-project/clang/test/CodeGen/new-pass-manager-opt-bisect.c

Source group: `group-005772-78372921834f`
Grouped report: `Docs/researches/groups/group-005772-78372921834f_research.md`

## `sources/llvm-project/clang/test/CodeGen/new-pass-manager-opt-bisect.c`
Purpose: checks that `-mllvm -opt-bisect-limit=-1` reports pass execution through Clang’s pipeline and that the legacy instruction selector still appears.  
Important symbols/configuration: single trivial `func`; `CHECK` asserts only one “running pass (1)” line and later `-isel`.  
Dependencies/integration: couples Clang driver/cc1 pass-pipeline setup to LLVM opt-bisect reporting.  
Risks/study notes: tiny test, but sensitive to pipeline naming/output changes rather than code generation semantics.
