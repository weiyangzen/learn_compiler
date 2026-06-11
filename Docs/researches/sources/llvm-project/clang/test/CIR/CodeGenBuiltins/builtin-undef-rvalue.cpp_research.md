# Research: sources/llvm-project/clang/test/CIR/CodeGenBuiltins/builtin-undef-rvalue.cpp

Source group: `group-005068-178579f3fa81`
Grouped report: `Docs/researches/groups/group-005068-178579f3fa81_research.md`

## `sources/llvm-project/clang/test/CIR/CodeGenBuiltins/builtin-undef-rvalue.cpp`
- Purpose: negative-path test for an unimplemented builtin (`__builtin_reduce_or`) ensuring CIR/LLVM still produce an undef rvalue after emitting a diagnostic.
- Important symbols: `expected-error` annotation, `cir.const #cir.undef : !s32i`, and LLVM store/return of `undef`.
- Dependencies/integration/risk/study notes: this is a failure-mode contract test; important because unimplemented builtin lowering must remain diagnosable without crashing the pipeline or fabricating a valid value.
