# Research: sources/llvm-project/clang/test/CodeGen/builtins-mips-msa.c

Source group: `group-005758-d425bb645330`
Grouped report: `Docs/researches/groups/group-005758-d425bb645330_research.md`

## `sources/llvm-project/clang/test/CodeGen/builtins-mips-msa.c`
- Purpose: broad CodeGen coverage for MIPS MSA builtins, checking that C intrinsics from `<msa.h>` lower to the expected `@llvm.mips.*` IR intrinsics.
- Important setup: lit requires `mips-registered-target`; run line enables `-target-feature +msa +fp64` and `-mfloat-abi hard`. Local `v8f16` typedef fills the half-precision vector gap beside MSA’s integer/float vector typedefs.
- Important symbols: one large `test()` function initializes signed/unsigned integer vectors plus `v8f16`/`v4f32`/`v2f64`, then exercises families such as `add*`, saturating ops, bit ops, compares, load/store, dot products, lane insert/extract, shifts/shuffles, and FP math.
- Dependencies/integration: depends on Clang’s MSA builtin definitions, `<msa.h>` signatures, and LLVM MIPS backend intrinsic naming/typing. This is effectively a front-end to backend ABI/lowering contract test.
- Risks/study notes: highly repetitive and intentionally exhaustive, so omissions or wrong `CHECK` types are the main maintenance risk. Several generic vector builtins (`and_v`, `or_v`, `xor_v`) are expected to bitcast through `<16 x i8>`, which is worth remembering when tracing apparent type mismatches.
