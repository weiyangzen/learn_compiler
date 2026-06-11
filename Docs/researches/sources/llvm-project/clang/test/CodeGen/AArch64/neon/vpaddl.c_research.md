# Research: sources/llvm-project/clang/test/CodeGen/AArch64/neon/vpaddl.c

Source group: `group-005112-0d716d295c1b`
Grouped report: `Docs/researches/groups/group-005112-0d716d295c1b_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/neon/vpaddl.c`
- Purpose: validates lowering of pairwise add-and-widen intrinsics (`vpaddl*`) and pairwise add-and-accumulate widen intrinsics (`vpadal*`) on AArch64 NEON.
- Important symbols/configuration: `+neon`, `-flax-vector-conversions=none`, optional CIR mode; LLVM checks use `mem2reg,sroa`. Intrinsic families under test are signed via `llvm.aarch64.neon.saddlp...` and unsigned via `llvm.aarch64.neon.uaddlp...`.
- Core lowering pattern: `vpaddl*` becomes a single `saddlp`/`uaddlp` call, sometimes preceded by bitcasts for wider element types; `vpadal*` computes the same widened pairwise sum and then adds it to the accumulator vector with ordinary `add`.
- Dependencies/integration role: ties `arm_neon.h` ACLE entry points to target intrinsics, and separately checks CIR’s `cir.call_llvm_intrinsic` emission path.
- Risks: tests are exact-intrinsic-name sensitive, so backend intrinsic renames or canonicalization changes would break them. The repeated bitcast scaffolding means ABI/IR representation changes for vector types would require broad updates.
- Study notes: good compact example of how Clang differentiates “compute widened pairwise sum” from “compute then accumulate”; also shows that signedness changes only the chosen LLVM intrinsic, not the surrounding IR structure.
