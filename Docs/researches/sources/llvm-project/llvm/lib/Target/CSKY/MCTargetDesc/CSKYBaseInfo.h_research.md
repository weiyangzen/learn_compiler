# Research: sources/llvm-project/llvm/lib/Target/CSKY/MCTargetDesc/CSKYBaseInfo.h

Source group: `group-006497-f6db93fdfb38`
Grouped report: `Docs/researches/groups/group-006497-f6db93fdfb38_research.md`

## `sources/llvm-project/llvm/lib/Target/CSKY/MCTargetDesc/CSKYBaseInfo.h`
- Purpose: small shared target definitions used across codegen and MC layers.
- Important symbols/configuration: `CSKYII::AddrMode` enum, target operand flags `MO_*`, `AddrModeMask`, and custom `CSKYOp::OperandType` values.
- Dependencies: includes `CSKYMCTargetDesc.h` and `MCInstrDesc.h`.
- Integration role: common vocabulary tying together TableGen TSFlags, frame-index legality checks, MC lowering, and custom operand typing.
- Risks: comments say definitions must match `CSKYInstrFormats.td`; drift between this header and TableGen would corrupt address-mode decoding and relocation handling.
- Study notes: this is the smallest but most cross-cutting file in the subset.
