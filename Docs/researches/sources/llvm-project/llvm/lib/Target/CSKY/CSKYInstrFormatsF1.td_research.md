# Research: sources/llvm-project/llvm/lib/Target/CSKY/CSKYInstrFormatsF1.td

Source group: `group-006496-27d85c86b6a4`
Grouped report: `Docs/researches/groups/group-006496-27d85c86b6a4_research.md`

## `sources/llvm-project/llvm/lib/Target/CSKY/CSKYInstrFormatsF1.td`
- Purpose: TableGen format library for FPUv2 (“Float1.0”) instructions and memory operands.
- Important symbols/configuration: `CSKYFP1Inst` requires `HasFPUv2_SF`; reusable classes cover unary/binary FP ALU ops, comparisons, accumulator forms, register-transfer/conversion ops, and memory addressing families like `F_I8_XY_MEM`, `F_XYZ_MEM`, with helper operands `Mem8SL2` and `FRRS`.
- Integration, risks, study notes: this file uses 4-bit FP register fields and separate v2 single/double register classes, matching the spill/load and inline-asm logic in C++; important to track multiclasses like `FT_XYZ`, `FT_XYAI_LD/ST`, and the predicate layering for double-float support.
