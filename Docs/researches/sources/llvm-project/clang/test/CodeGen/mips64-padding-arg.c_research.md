# Research: sources/llvm-project/clang/test/CodeGen/mips64-padding-arg.c

Source group: `group-005771-3f8422d39942`
Grouped report: `Docs/researches/groups/group-005771-3f8422d39942_research.md`

## `sources/llvm-project/clang/test/CodeGen/mips64-padding-arg.c`
Purpose: ABI regression for MIPS argument padding under `n64` versus `o32`. Key symbols are `S0`, `S16`, and `foo1`-`foo10`; the `RUN` lines vary triple, `-target-abi n64`, and `+fp64`, while `FileCheck` looks for inserted `i64 undef` padding slots before aligned aggregates/`long double` and after hidden `sret` args. Integration role is Clang’s MIPS ABI lowering; main risk is silent call ABI breakage from missing or extra padding, especially when O32 must not pad.
