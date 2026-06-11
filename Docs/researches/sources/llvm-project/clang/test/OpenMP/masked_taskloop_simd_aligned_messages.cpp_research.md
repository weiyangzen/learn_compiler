# Research: sources/llvm-project/clang/test/OpenMP/masked_taskloop_simd_aligned_messages.cpp

Source group: `group-005878-ab94ddef3b78`
Grouped report: `Docs/researches/groups/group-005878-ab94ddef3b78_research.md`

## `sources/llvm-project/clang/test/OpenMP/masked_taskloop_simd_aligned_messages.cpp`
Diagnostic test for `aligned(...)` on `masked taskloop simd`, focusing on nested-name parsing, pointer/reference eligibility, constant-expression alignment values, power-of-two warnings, and template-dependent alignments. Key visible symbols are `B::ib`, `B::bfoo`, `X::x`, global `z`, and the template instantiations with negative/zero alignment. This integrates with SIMD clause parsing layered onto the masked-taskloop directive; risk is parser ambiguity around `:` vs `::`, which this file explicitly locks down.
