# Research: sources/llvm-project/clang/test/Sema/aarch64-sve-intrinsics/acle_neon_sve_bridge.cpp

Source group: `group-006044-de2726807dbd`
Grouped report: `Docs/researches/groups/group-006044-de2726807dbd_research.md`

## `sources/llvm-project/clang/test/Sema/aarch64-sve-intrinsics/acle_neon_sve_bridge.cpp`
- Purpose: tests guarded inclusion of `arm_neon_sve_bridge.h` and use of a bridge intrinsic under a per-function target attribute.
- Key symbols/config: inclusion is gated by `__ARM_NEON_SVE_BRIDGE`; `foo` is `__attribute__((target("+sve")))` and calls `svget_neonq_u32`.
- Integration role: ensures bridge macros/header surface and target attribute handling cooperate without whole-TU SVE enablement.
- Risks/study notes: only one bridge intrinsic is covered; the file assumes the macro is defined appropriately by the compiler environment.
