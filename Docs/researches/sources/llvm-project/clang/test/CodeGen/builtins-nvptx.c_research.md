# Research: sources/llvm-project/clang/test/CodeGen/builtins-nvptx.c

Source group: `group-005758-d425bb645330`
Grouped report: `Docs/researches/groups/group-005758-d425bb645330_research.md`

## `sources/llvm-project/clang/test/CodeGen/builtins-nvptx.c`
- Purpose: large umbrella CodeGen test for NVPTX builtins spanning special registers, sync/vote/shuffle, atomics, async copy, mbarriers, loads, and many numeric conversion intrinsics.
- Important setup: extensive run matrix across PTX 62/63/70/72/78/81/86/87/88 and SM 53 through 120a, with both `nvptx` and `nvptx64`; `ERROR_CHECK` runs verify diagnostic gating on unsupported architectures.
- Important symbols: sections are organized by behavior: special-register readers (`read_tid`, `read_ids`, etc.), math/synchronization helpers, `nvvm_atom` for generic and scoped atomics, `nvvm_ldg`/`nvvm_ldu` for invariant and uniform loads, warp shuffle/vote, `nvvm_nanosleep`, `nvvm_mbarrier`, `nvvm_async_copy`, and many PTX-versioned conversion helpers for `bf16`, `f16`, `tf32`, and newer low-precision formats.
- Dependencies/integration: this file sits at the Clang builtin-to-NVVM boundary. It depends on correct builtin definitions, address-space typing, pointer-width differences (`LP32`/`LP64`), and target-feature diagnostics.
- Risks/study notes: it doubles as availability documentation. The most failure-prone areas are scoped atomics, address-space-specific async/mbarrier builtins, and the newer format-conversion families whose names encode rounding, relu, satfinite, and architecture feature subsets.
