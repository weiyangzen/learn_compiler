# Research: sources/llvm-project/clang/test/Driver/hip-spirv-linker-crash.c

Source group: `group-005810-c31c1f5104f5`
Grouped report: `Docs/researches/groups/group-005810-c31c1f5104f5_research.md`

## `sources/llvm-project/clang/test/Driver/hip-spirv-linker-crash.c`
Purpose: regression test that SPIR-V compilation does not forward irrelevant `-Xlinker`/`-mllvm` args into the internal `llvm-link` step. Important check: `llvm-link` appears, but `opt-bisect-limit` and `-mllvm` do not. Integration role: argument filtering correctness inside a multi-step device pipeline. Risk/study note: narrow crash-prevention test, but valuable because it guards an internal-tool invocation boundary.
