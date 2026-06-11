# Research: sources/llvm-project/clang/test/Driver/loongarch-relax-features.c

Source group: `group-005812-93a5a337b132`
Grouped report: `Docs/researches/groups/group-005812-93a5a337b132_research.md`

## `sources/llvm-project/clang/test/Driver/loongarch-relax-features.c`
Purpose: checks default and explicit `-mrelax`/`-mno-relax` feature strings in emitted IR for LoongArch32 and LoongArch64. Notably, LA64 defaults include `+d,+f,+lsx,+relax,+ual`, while LA32 is minimal. Integration role: ensures relaxation is represented as a target feature and that default feature sets differ by triple width. Study note: this is IR-only, not `-###`-based.
