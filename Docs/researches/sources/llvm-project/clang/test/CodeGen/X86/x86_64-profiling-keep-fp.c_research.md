# Research: sources/llvm-project/clang/test/CodeGen/X86/x86_64-profiling-keep-fp.c

Source group: `group-005736-0bcbeaec570c`
Grouped report: `Docs/researches/groups/group-005736-0bcbeaec570c_research.md`

## `sources/llvm-project/clang/test/CodeGen/X86/x86_64-profiling-keep-fp.c`
Purpose: Check profiling (`-pg`) preserves a frame pointer on x86_64 even at `-O3`. Important symbols/config: trivial `main`; RUN lines vary `-mframe-pointer=non-leaf/all`. Dependencies/integration: assembly-level check for `pushq %rbp`. Risks/study notes: tiny code, but important backend policy test for profiling compatibility.
