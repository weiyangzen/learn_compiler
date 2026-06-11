# Research: sources/llvm-project/clang/test/OpenMP/unroll_codegen_unroll_for_attr.cpp

Source group: `group-006018-3f292ff1ab60`
Grouped report: `Docs/researches/groups/group-006018-3f292ff1ab60_research.md`

## `sources/llvm-project/clang/test/OpenMP/unroll_codegen_unroll_for_attr.cpp`
Purpose: same semantic/codegen coverage as the prior test, but via the C++ attribute spelling `[[omp::sequence(directive(for), directive(unroll partial), directive(unroll partial))]]`. Important symbols are `func`, `body`, and the identical IR/metadata expectations proving attribute-based directive sequencing maps to the pragma path. Dependencies/integration: OpenMP attribute parsing, semantic lowering to directive stacks, LLVM IR emission, and PCH round-trip. Risk/study note: this is mainly parity coverage; if pragma and attribute paths diverge, this catches it.
