# Research: sources/llvm-project/clang/test/CodeGen/AArch64/neon-ldst-one-rcpc3.c

Source group: `group-005108-14e6abd1f6bf`
Grouped report: `Docs/researches/groups/group-005108-14e6abd1f6bf_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/neon-ldst-one-rcpc3.c`

Purpose: Clang CodeGen regression test for AArch64 NEON RCpc3 lane load/store intrinsics. It verifies that selected `vldap1*` intrinsics lower to `load atomic ... acquire` plus `insertelement`, and `vstl1*` lower to `extractelement` plus `store atomic ... release` in emitted LLVM IR.

Important symbols/configuration:
- `// RUN:` uses `%clang_cc1` with `-triple aarch64`, `-target-feature +neon`, `-target-feature +rcpc3`, and pipes IR through `opt -passes=mem2reg,sroa` before `FileCheck`.
- `// REQUIRES: aarch64-registered-target` gates the test to AArch64-enabled builds.
- `#include <arm_neon.h>` pulls in the ACLE NEON intrinsic declarations and vector typedefs.
- Test functions cover 64-bit lane forms for `u64`, `s64`, `f64`, and `p64`, in both 128-bit (`q`, 2-lane) and 64-bit (1-lane) vector variants:
  - Loads: `vldap1q_lane_*`, `vldap1_lane_*`
  - Stores: `vstl1q_lane_*`, `vstl1_lane_*`
- Lane immediates are fixed literals (`1` for 2-lane vectors, `0` for 1-lane vectors), so the test is specifically about valid constant-lane lowering.

Dependencies:
- Depends on Clang’s NEON intrinsic headers mapping these ACLE names to the right builtin semantics.
- Depends on LLVM IR canonicalization from `mem2reg`/`sroa`; the `CHECK` lines are written against the optimized IR shape, not raw `-emit-llvm` output.
- Depends on `FileCheck` pattern stability for bitcasts around vector/floating-point representations.

Integration role:
- Sits in `clang/test/CodeGen/AArch64`, so it is a front-end/lowering test rather than backend instruction selection coverage.
- Protects the contract that RCpc3 lane intrinsics become acquire/release atomic scalar memory ops embedded into vector lane manipulation, which is ABI-relevant for correctness of generated synchronization semantics.

Risks:
- Fragile to harmless IR shape changes, especially extra/elided `bitcast` patterns and the special scalarization path for `float64x1_t`.
- Coverage is narrow: only 64-bit element types, only one legal lane per width, and only acquire/release semantics indirectly observed via IR opcodes.
- It does not validate final machine instructions, only Clang-emitted LLVM IR after a fixed optimization pipeline.

Study notes:
- The repeated `bitcast`/`insertelement`/`extractelement` structure shows these intrinsics are modeled as scalar atomic accesses plus vector reconstruction, not true vector atomics.
- `poly64*` shares the same IR shape as integer types, indicating no special lowering beyond element type interpretation.
- `float64*` forms need extra representation shuffling because LLVM IR preserves `double` element typing through the atomic load/store.
