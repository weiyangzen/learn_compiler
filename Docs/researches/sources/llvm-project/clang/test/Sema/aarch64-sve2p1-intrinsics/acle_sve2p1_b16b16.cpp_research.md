# Research: sources/llvm-project/clang/test/Sema/aarch64-sve2p1-intrinsics/acle_sve2p1_b16b16.cpp

Source group: `group-006046-001ddfd99e94`
Grouped report: `Docs/researches/groups/group-006046-001ddfd99e94_research.md`

## `sources/llvm-project/clang/test/Sema/aarch64-sve2p1-intrinsics/acle_sve2p1_b16b16.cpp`
Feature-gating test for the `sve-b16b16` extension in both SVE and SME streaming contexts. `MODE_ATTR` conditionally applies `__arm_streaming`, `test_with_sve_b16b16` is a positive compile path under `__attribute__((target("sve-b16b16")))`, and `test_no_sve_b16b16` asserts failures for BF16 arithmetic, clamp, lane multiply, and fused ops without that feature. It depends on `<arm_sve.h>` and target attributes, integrating with Clang’s per-function target-feature model; study note: this is a good example of mixed TU-wide and function-local feature enablement.
