# Research: sources/llvm-project/clang/test/CodeGen/PowerPC/builtins-ppc-p9vector.c

Source group: `group-005172-3829a2166721`
Grouped report: `Docs/researches/groups/group-005172-3829a2166721_research.md`

## `sources/llvm-project/clang/test/CodeGen/PowerPC/builtins-ppc-p9vector.c`
- Purpose: Power9 vector builtin coverage for string/scan-style helpers, compare-not-equal, bit counts, exponent/significand extraction, variable-length loads/stores, half-precision conversions, lane insert/extract helpers, and sign extension.
- Configuration: runs in BE and LE modes, both with `+power9-vector +isa-v207-instructions`; also varies `-flax-vector-conversions` between `integer` and `none`.
- Important symbols: `test1`..`test119` each isolate one builtin family; globals provide every relevant vector/scalar type and backing arrays for memory builtins.
- Codegen patterns under test: compare intrinsics plus bit scan lowering (`vec_first_match_*`, `vec_first_mismatch_*`), new compare-not-equal builtins, `cttz/ctpop`, VSX exponent/significand helpers, `lxvl/stxvl/lxvll/stxvll`, FP16 pack/unpack helpers, and endian-sensitive `xxinsertw`/`xxextractuw`.
- Dependencies: `<altivec.h>` Power9 APIs, LLVM PPC Altivec/VSX intrinsics, and endian-specific lane numbering semantics.
- Integration role: serves as regression coverage for many Power9-only high-level convenience builtins whose lowering is nontrivial and often target-endian dependent.
- Risks: BE/LE divergence is central here. Many checks validate different intrinsic choices or shuffle masks by endianness; any lane-numbering refactor can cause widespread churn. Some helpers expand into multiple generic IR ops instead of one intrinsic, increasing brittleness.
- Study notes: `vec_first_*_index` functions reveal the implementation strategy: compare mask -> count leading/trailing zeros in a `<2 x i64>` mask -> extract lane -> adjust by 64 -> scale by element width. `vec_pack_to_short_fp32` and FP16 extract helpers are useful examples of mixed `vperm`, `bitcast`, and conversion intrinsic lowering.
