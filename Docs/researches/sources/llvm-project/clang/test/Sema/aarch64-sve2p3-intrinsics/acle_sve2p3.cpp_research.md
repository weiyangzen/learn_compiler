# Research: sources/llvm-project/clang/test/Sema/aarch64-sve2p3-intrinsics/acle_sve2p3.cpp

Source group: `group-006046-001ddfd99e94`
Grouped report: `Docs/researches/groups/group-006046-001ddfd99e94_research.md`

## `sources/llvm-project/clang/test/Sema/aarch64-sve2p3-intrinsics/acle_sve2p3.cpp`
Negative feature-gating test for SVE2.3/SME2.3 `svabal` intrinsics. `SVE_ACLE_FUNC` again abstracts overloaded vs suffixed names, and `test_svabal(...)` checks signed/unsigned widening absolute-accumulate vector and `_n` scalar forms for `s16/s32/s64` and `u16/u32/u64`. It depends on `<arm_sve.h>` and verifies frontend target-feature requirements only; study note: this is a small, focused pattern for onboarding a new ACLE intrinsic family.
