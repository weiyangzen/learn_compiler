# Research: sources/llvm-project/clang/test/CIR/CodeGen/partial-array-cleanup.cpp

Source group: `group-005061-9cb7958c2be6`
Grouped report: `Docs/researches/groups/group-005061-9cb7958c2be6_research.md`

## `sources/llvm-project/clang/test/CIR/CodeGen/partial-array-cleanup.cpp`
Purpose: verifies how CIR lowers array construction/destruction with exceptions, especially partial cleanup for fixed arrays, VLAs, multidimensional VLAs, VLA-of-constant-array, and init-list fill. Important symbols are `S`, `cir.array.ctor`/`cir.array.dtor`, `cir.cleanup.scope`, `cir.stacksave`/`cir.stackrestore`, and the explicit `CIR-BEFORE-LPP` vs lowered `CIR` checks. Integration role: this is a lowering-prepare regression test that compares CIR high-level array ops to explicit constructor/destructor loops in CIR, LLVM via CIR, and OGCG. Risks/study notes: partial-dtor correctness depends on iterator bookkeeping, zero-length guards, reverse destruction, and preserving EH semantics; the multi-dim/VLA cases show flattening into element-count arithmetic.
