# Research: sources/llvm-project/clang/test/CIR/CodeGenBuiltins/X86/avx512-reduceIntrin.c

Source group: `group-005065-517b6767c829`
Grouped report: `Docs/researches/groups/group-005065-517b6767c829_research.md`

## `sources/llvm-project/clang/test/CIR/CodeGenBuiltins/X86/avx512-reduceIntrin.c`
Purpose: tests AVX-512 reduction intrinsics for floating add/mul and the fast-math behavior carried into LLVM.

Important symbols/configuration: `-O2`, `skylake-avx512`; functions `_mm512_reduce_add_pd/ps` and `_mm512_reduce_mul_pd/ps`. CIR checks `cir.call_llvm_intrinsic "vector.reduce.fadd"` / `"vector.reduce.fmul"` and explicit calls to builtin helper functions; LLVM/OGCG inspect `llvm.vector.reduce.*` and `reassoc` on OGCG.

Dependencies/integration role: bridges x86 builtin wrappers to generic LLVM reduction intrinsics, showing CIR uses target-independent reductions for AVX-512 helpers.

Risks/study notes: fast-math flags are central: OGCG expects `reassoc`, and the test explicitly guards against stray placement. This is about IR semantics more than x86-specific instruction selection.
