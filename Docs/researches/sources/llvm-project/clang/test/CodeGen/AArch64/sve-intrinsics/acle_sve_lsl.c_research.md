# Research: sources/llvm-project/clang/test/CodeGen/AArch64/sve-intrinsics/acle_sve_lsl.c

Source group: `group-005133-7ba6d8dbb841`
Grouped report: `Docs/researches/groups/group-005133-7ba6d8dbb841_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve-intrinsics/acle_sve_lsl.c`
- Purpose: Exhaustive CodeGen coverage for SVE logical shift-left intrinsics: elementwise `svlsl_*`, wide-count `svlsl_wide_*`, and scalar-count `svlsl_wide_n_*`, across `_z`, `_m`, and `_x` policy variants.
- Important symbols/configuration: `MODE_ATTR`/`SVE_ACLE_FUNC` match the common ACLE test pattern; `-fclang-abi-compat=latest` is enforced on all runs; tests span signed and unsigned vector element types and `svuint64_t` or `uint64_t` shift counts for wide forms.
- Dependencies: `<arm_sve.h>`; LLVM intrinsics such as `llvm.aarch64.sve.lsl.*`, `llvm.aarch64.sve.lsl.u.*`, `llvm.aarch64.sve.lsl.wide.*`, and `llvm.aarch64.sve.convert.from.svbool.*`; `FileCheck` and `opt`.
- Integration role: Verifies Clang’s policy lowering rules: `_z` zeroes inactive lanes via `select`, `_m` preserves/inherits inactive lanes by passing the source vector through, `_x` lowers to the “u” variant without explicit zeroing. For element widths smaller than predicate granularity, `svbool_t` is converted to narrower predicate vectors before the intrinsic call.
- Risks: The file is highly repetitive, so ABI or intrinsic-name changes require bulk regeneration; `_x` semantics are easy to regress because they rely on different LLVM intrinsic spellings rather than just different pre-processing of operands; wide scalar forms depend on correct scalar splat generation with `insertelement`/`shufflevector`.
- Study notes: This file is useful for learning how ACLE policy suffixes map to IR shape, and how scalable predicates are narrowed from `<vscale x 16 x i1>` to width-specific masks.
