# Research: sources/llvm-project/clang/test/CodeGen/arm-mve-intrinsics/cplusplus.cpp

Source group: `group-005740-787a39f627bd`
Grouped report: `Docs/researches/groups/group-005740-787a39f627bd_research.md`

## `sources/llvm-project/clang/test/CodeGen/arm-mve-intrinsics/cplusplus.cpp`
- Purpose: targeted C++ CodeGen regression test for ARM MVE intrinsics, with emphasis on overload resolution, polymorphic-vs-typed entry points, and C++ ABI-visible mangled names.
- Configuration: two `RUN:` lines compile as C++ for the same Thumb v8.1-M MVE target, once normally and once with `POLYMORPHIC`; IR is simplified with `mem2reg` and matched with `FileCheck`.
- Important symbols/patterns:
  - Mangled `CHECK-LABEL` names confirm ABI exposure of MVE vector/predicate types in C++.
  - Constant-immediate bit ops: `vbicq_n_s16`, `vbicq_n_u32`, `vorrq_n_s32`, `vorrq_n_u16`; checks show immediates canonicalized into splat constants in LLVM IR.
  - Compare coverage is narrower than `compare.c` but explicitly includes polymorphic `vcmpeqq` and scalar-broadcast `vcmpeqq_n_f16`.
  - Memory operations exercise load/store lowering: `vld1q_u16`, predicated `vst1q_p_s32` via `llvm.masked.store`, and gather/scatter writeback intrinsics `vldrdq_gather_base_wb_s64` / `vstrwq_scatter_base_wb_u32`.
- Dependencies/integration role: depends on `<arm_mve.h>` and LLVM ARM MVE intrinsics. This file complements the C tests by validating the C++ frontend path: overload selection, name mangling, and correct lowering of more ABI-sensitive operations like predicated stores and writeback gathers/scatters.
- Risks:
  - Immediate constants appear sign-reinterpreted in IR (`0xd500` -> `11007`, `0xf000` -> `-4096`), so tests depend on canonical IR constant printing rather than source literal spelling.
  - Writeback intrinsics mutate the address vector in memory; these checks only verify basic IR structure, not broader aliasing or optimization behavior.
  - Coverage is intentionally selective; many C++ overload combinations are not represented here.
- Study notes: this file is most useful for understanding how C++ MVE types surface in symbol names and how higher-level overloaded intrinsics map to generic LLVM operations such as `and`/`or`, masked stores, and MVE gather/scatter intrinsics.
