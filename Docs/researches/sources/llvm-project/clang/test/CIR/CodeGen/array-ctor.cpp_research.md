# Research: sources/llvm-project/clang/test/CIR/CodeGen/array-ctor.cpp

Source group: `group-005052-e6f12259ac37`
Grouped report: `Docs/researches/groups/group-005052-e6f12259ac37_research.md`

## `sources/llvm-project/clang/test/CIR/CodeGen/array-ctor.cpp`
- Purpose: checks lowering of `cir.array.ctor` into explicit construction loops for arrays of class type.
- Key symbols: `struct S { S(); }`, `foo()`, `zero_sized()`, `multi_dimensional()`.
- Configuration: inspects IR before `cir-lowering-prepare` and after, plus LLVM and classic LLVM output.
- Integration role: verifies the canonical lowering shape: compute start/end pointers, keep an iterator alloca, loop with `ptr_stride`, and skip emission for zero-sized arrays.
- Risks/study notes: multi-dimensional arrays are flattened before construction; zero-length arrays are an important no-op case so constructor calls must disappear entirely.
