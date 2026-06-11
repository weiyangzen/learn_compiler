# Research: sources/llvm-project/clang/test/CodeGen/no-skipped-passes-O0-opt-bisect.c

Source group: `group-005772-78372921834f`
Grouped report: `Docs/researches/groups/group-005772-78372921834f_research.md`

## `sources/llvm-project/clang/test/CodeGen/no-skipped-passes-O0-opt-bisect.c`
Purpose: checks that under the new pass manager no passes are reported as skipped at `-O0` or with `-opt-bisect-limit=0`, even with feature-triggered instrumentation pipelines.  
Important symbols/configuration: many `RUN` lines enabling coroutines, sanitizers, coverage, memory profiling; single `func`; `CHECK-NOT: Skipping pass`.  
Dependencies/integration: validates Clang pipeline construction and LLVM pass-manager debug output.  
Risks/study notes: output-policy regression test, not a CodeGen semantics test.
