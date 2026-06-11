# Research: sources/llvm-project/clang/test/CIR/CodeGen/array-dtor.cpp

Source group: `group-005052-e6f12259ac37`
Grouped report: `Docs/researches/groups/group-005052-e6f12259ac37_research.md`

## `sources/llvm-project/clang/test/CIR/CodeGen/array-dtor.cpp`
- Purpose: checks lowering of `cir.array.dtor` into reverse-order destruction loops.
- Key symbols: `struct S { ~S(); }`, `test_cleanup_array()`, `test_cleanup_zero_length_array()`, `multi_dimensional()`.
- Configuration: uses pre-lowering and post-lowering CIR plus LLVM/classic output.
- Integration role: mirrors constructor lowering but in reverse: initialize iterator to end, stride by `-1`, destroy previous element, and stop at the start pointer.
- Risks/study notes: reverse destruction order is semantically required for C++; the flattened multi-dimensional case confirms CIR reuses the same linearized element traversal for teardown.
