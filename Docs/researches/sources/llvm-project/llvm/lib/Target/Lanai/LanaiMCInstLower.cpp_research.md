# Research: sources/llvm-project/llvm/lib/Target/Lanai/LanaiMCInstLower.cpp

Source group: `group-006519-6f8d1569f2cc`
Grouped report: `Docs/researches/groups/group-006519-6f8d1569f2cc_research.md`

## `sources/llvm-project/llvm/lib/Target/Lanai/LanaiMCInstLower.cpp`
Purpose: lowers `MachineInstr` to `MCInst` for asm/object emission. Important symbols: symbol lookup helpers for globals/block addresses/external symbols/jump tables/constant pools, `LowerSymbolOperand`, and `Lower`. Dependencies/integration: used by asm printer path; maps `LanaiII` operand flags to `Lanai::Specifier` wrappers (`S_None`, `S_ABS_HI`, `S_ABS_LO`) and preserves offsets through `MCBinaryExpr`. Risks/study notes: only explicit operand kinds are handled; unexpected machine operands abort. Jump-table and constant-pool symbols are constructed manually from function number and index, so naming must match consumer expectations.
