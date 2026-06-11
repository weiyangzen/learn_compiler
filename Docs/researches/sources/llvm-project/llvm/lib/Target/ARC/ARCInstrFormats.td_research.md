# Research: sources/llvm-project/llvm/lib/Target/ARC/ARCInstrFormats.td

Source group: `group-006470-3b2ee163aaee`
Grouped report: `Docs/researches/groups/group-006470-3b2ee163aaee_research.md`

## `sources/llvm-project/llvm/lib/Target/ARC/ARCInstrFormats.td`
Defines the raw TableGen instruction-format classes and operand encodings for ARC 16/32/48/64-bit instructions. This is the binary-layout foundation for assembler, disassembler, MC layer, and opcode generation.

Important contents:
- Operand classes: `immU`, `immS`, `immC`, `MEMrs9`, `MEMrlimm`, branch-target types, reduced-register operands.
- Format classes for branches, unary/binary ops, loads/stores, compact 16-bit ops, stack ops, and conditional forms.
- Encodes ARC-specific address mode, cache mode, sign-extension mode, and data-size mode into reusable fields.
- `InstARC` stores `AA` in `TSFlags{1-0}`, later consumed by `ARCInstrInfo` for pre/post-increment detection.

Integration:
- Used by `ARCInstrInfo.td` to define actual instructions.
- Decoder method names here must match implementations in `ARCDisassembler.cpp`.

Risks / study notes:
- Binary-field comments are high-value for ABI/tooling study; they explain odd encodings like split register fields and LImm sentinel register `0x3e`.
- `BaseOpcode` and flag fields are also used by instruction-relations/mapping logic, not just emission.
