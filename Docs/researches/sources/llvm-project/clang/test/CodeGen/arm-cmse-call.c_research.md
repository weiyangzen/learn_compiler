# Research: sources/llvm-project/clang/test/CodeGen/arm-cmse-call.c

Source group: `group-005739-cf67c06400b0`
Grouped report: `Docs/researches/groups/group-005739-cf67c06400b0_research.md`

## `sources/llvm-project/clang/test/CodeGen/arm-cmse-call.c`
Purpose: validates `cmse_nonsecure_call` propagation through globals, typedefs, arrays, and indexed indirect calls. The important behavior is that only calls through qualified pointers receive the `"cmse_nonsecure_call"` attribute, regardless of how much type sugar or array indirection is involved. Study note: this file is mainly about preserving security qualifiers through type desugaring and lvalue-to-rvalue transformations.
