# Research: sources/llvm-project/clang/test/CodeGen/builtins-nvptx-native-half-type.c

Source group: `group-005758-d425bb645330`
Grouped report: `Docs/researches/groups/group-005758-d425bb645330_research.md`

## `sources/llvm-project/clang/test/CodeGen/builtins-nvptx-native-half-type.c`
- Purpose: feature-gated native-half builtin coverage across multiple PTX/SM combinations with `-fnative-half-type`.
- Important setup: many run lines vary `sm_53`, `sm_75`, `sm_80`, `sm_86`, PTX 65/70/72, and both `nvptx`/`nvptx64`. Checks are split by prefixes like `CHECK_PTX70_SM80`.
- Important symbols: small device functions group builtin families by availability: `nvvm_ex2_sm75`, min/max on SM80 and SM86, FMA families on SM53/SM80, `fabs`, plus `nvvm_ldg_native_half_types` and `nvvm_ldu_native_half_types`.
- Dependencies/integration: directly tests Clang feature gating for NVVM half builtins and correct lowering to PTX-version-specific intrinsics.
- Risks/study notes: availability is architecture-sensitive, so the `#if __CUDA_ARCH__` guards are part of the test contract. This file is a good quick map from half builtin family to minimum SM/PTX level.
