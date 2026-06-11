# Research: sources/llvm-project/clang/test/CodeGen/RISCV/rvv-intrinsics-handcrafted/vfncvtbf16-out-of-range.c

Source group: `group-005707-a5e7af484d53`
Grouped report: `Docs/researches/groups/group-005707-a5e7af484d53_research.md`

## `sources/llvm-project/clang/test/CodeGen/RISCV/rvv-intrinsics-handcrafted/vfncvtbf16-out-of-range.c`
Purpose: checks RM validation for BF16 narrowing conversion intrinsics. Unlike the broad `vfncvt` file, this one is narrowly focused on BF16 conversion forms.

Important symbols/configuration: the family is `__riscv_vfncvtbf16_f_f_w_bf16m1_rm_*`, with bad RM `5` against valid `[0, 4]`. Required feature gating is `+zvfbfmin`, and the visible forms are `_m`, `_tu`, `_tum`, `_tumu`, and `_mu`.

Dependencies/integration role: covers extension-specific BF16 header APIs and their semantic metadata. It ensures BF16-specific builtins follow the same RM rules as general FP conversions.

Risks/study notes: there is no plain unmasked non-`tu` case visible here, so this file mainly targets policy-suffixed BF16 APIs. It is useful when tracing which features gate BF16 conversion support.
