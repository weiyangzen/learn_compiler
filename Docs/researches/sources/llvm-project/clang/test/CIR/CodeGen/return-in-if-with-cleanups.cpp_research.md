# Research: sources/llvm-project/clang/test/CIR/CodeGen/return-in-if-with-cleanups.cpp

Source group: `group-005061-9cb7958c2be6`
Grouped report: `Docs/researches/groups/group-005061-9cb7958c2be6_research.md`

## `sources/llvm-project/clang/test/CIR/CodeGen/return-in-if-with-cleanups.cpp`
Purpose: regression test for MLIR validity when an early `return` appears inside an `if` whose body has cleanup scopes. Important symbols are destructor-bearing `S`, function `f(bool)`, and the requirement that the `cir.if` region still ends with `cir.yield`. Integration role: this guards CIR structural correctness after cleanup insertion, not runtime semantics. Risks/study notes: this is a verifier-oriented test; missing terminators after cleanup rewriting can break pipelines before codegen.
