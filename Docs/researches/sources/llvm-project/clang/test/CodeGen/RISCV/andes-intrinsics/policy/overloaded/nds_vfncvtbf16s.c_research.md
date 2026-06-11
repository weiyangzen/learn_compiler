# Research: sources/llvm-project/clang/test/CodeGen/RISCV/andes-intrinsics/policy/overloaded/nds_vfncvtbf16s.c

Source group: `group-005177-d6252bc780cd`
Grouped report: `Docs/researches/groups/group-005177-d6252bc780cd_research.md`

## `sources/llvm-project/clang/test/CodeGen/RISCV/andes-intrinsics/policy/overloaded/nds_vfncvtbf16s.c`
Purpose: tests overloaded narrowing FP32-to-BF16 Andes conversion intrinsics `__riscv_nds_vfncvt_bf16_tu`. It requires `+v` and `+xandesvbfhcvt`, covers LMUL pairings from `f32mf2 -> bf16mf4` through `f32m8 -> bf16m4`, and includes both implicit and explicit-rounding variants. Important symbols are overloaded `__riscv_nds_vfncvt_bf16_tu(...)` calls, optional `__RISCV_FRM_RNE`, and the check distinction between implicit rounding immediate `7` and explicit `0`. Integration role: validates that overloaded rounding-bearing APIs choose `llvm.riscv.nds.vfncvt.bf16.s.*` with the right destination/source vector widths. Risks/study notes: only `_tu` is covered, so masked/policy forms are not exercised; the key thing is the interaction between overload resolution and optional rounding-argument forms.
