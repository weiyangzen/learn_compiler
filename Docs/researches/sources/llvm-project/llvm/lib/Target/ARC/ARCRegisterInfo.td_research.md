# Research: sources/llvm-project/llvm/lib/Target/ARC/ARCRegisterInfo.td

Source group: `group-006470-3b2ee163aaee`
Grouped report: `Docs/researches/groups/group-006470-3b2ee163aaee_research.md`

## `sources/llvm-project/llvm/lib/Target/ARC/ARCRegisterInfo.td`
Defines ARC register classes and register numbering. This is the source of generated register enums, classes, DWARF mappings, and callee-save masks.

Important contents:
- Core GPRs `R0..R63`, named aliases for `GP`, `FP`, `SP`, `ILINK`, `BLINK`.
- `STATUS32` auxiliary register in `SREG`.
- `GPR32` contains all 32-bit core registers plus extension regs; `AltOrders` restrict allocation preference away from extension regs.
- `GPR_S` models the compact-register subset used by 16-bit encodings.

Integration:
- Used by generated MC/CodeGen register info and by many TableGen operand classes.
- DWARF numbers match core register numbers where defined.

Risks / study notes:
- `R25` is defined normally here but later reserved in C++; that split is important for reading allocator behavior.
- `STATUS32` deliberately lacks DWARF numbering.
