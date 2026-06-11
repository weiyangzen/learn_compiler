# Research: sources/llvm-project/llvm/lib/Target/AMDGPU/Utils/SIDefinesUtils.h

Source group: `group-006466-931be8774998`
Grouped report: `Docs/researches/groups/group-006466-931be8774998_research.md`

## `sources/llvm-project/llvm/lib/Target/AMDGPU/Utils/SIDefinesUtils.h`
- Purpose: provides small helpers for converting AMDGPU bitfield complement macros from `SIDefines.h` into usable shift/mask data and `MCExpr` trees.
- Important symbols: `getShiftMask(unsigned Value)`, `maskShiftSet`, and `maskShiftGet`.
- Behavior: `getShiftMask` interprets a complement-style constant `C_* == ~(mask << shift)` and returns `(shift, mask)`; the two `maskShift*` helpers build symbolic `MCBinaryExpr` sequences for field insertion and extraction.
- Integration role: `AMDKernelCodeTUtils.cpp` uses these helpers to parse and print symbolic subfields inside `compute_pgm_resource{1,2}` and `code_properties`.
- Dependencies: `MCExpr`, `MCContext`, `MCConstantExpr`, `MCBinaryExpr`.
- Risks/study notes: `getShiftMask` assumes a contiguous bitfield complement encoding and does no validation; masks are `unsigned`, so this utility is implicitly shaped around 32-bit register fields.
