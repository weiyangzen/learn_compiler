# Research: sources/llvm-project/clang/test/CodeGen/arm-mve-intrinsics/vsubq.c

Source group: `group-005746-d929134fa14a`
Grouped report: `Docs/researches/groups/group-005746-d929134fa14a_research.md`

## `sources/llvm-project/clang/test/CodeGen/arm-mve-intrinsics/vsubq.c`
- Purpose: Tests ordinary MVE subtraction for integer and floating vector types, with attention to strict FP mode and predicated/scalar forms.
- Important symbols/config: `test_vsubq_*`, `_m_*`, `_x_*`, `_n_*`, `_m_n_*`, `_x_n_*`; RUN matrix toggles `POLYMORPHIC` and strict FP; optimization pass is `sroa`.
- Dependencies: `<arm_mve.h>`; plain integer lowering uses IR `sub`, non-strict FP uses `fsub`, strict FP uses `llvm.arm.mve.vsub.*`; predicated variants use `llvm.arm.mve.sub.predicated.*`; scalar forms rely on broadcast shuffles.
- Integration role: Shows how Clang keeps integer/non-strict float ops generic when possible but switches floating subtraction to target intrinsics under strict semantics, even for predicated and scalar-broadcast variants.
- Risks: Only selected type combinations are present, so behavior for many other vector widths is unverified here. Strict-mode expectations depend on attribute numbering and exact intrinsic choice.
- Study notes: The contrast between `u32` integer `sub` and `f16/f32` strict intrinsics is the main design signal in this file.
