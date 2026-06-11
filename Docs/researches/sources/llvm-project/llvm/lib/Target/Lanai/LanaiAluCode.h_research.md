# Research: sources/llvm-project/llvm/lib/Target/Lanai/LanaiAluCode.h

Source group: `group-006518-b7bbf3b33fd2`
Grouped report: `Docs/researches/groups/group-006518-b7bbf3b33fd2_research.md`

## `sources/llvm-project/llvm/lib/Target/Lanai/LanaiAluCode.h`
- Purpose: central encoding/decoding helpers for Lanai ALU operator fields, including pre/post increment markers.
- Important symbols: `LPAC::AluCode`, `Lanai_PRE_OP`, `Lanai_POST_OP`, `encodeLanaiAluCode`, `getAluOp`, `isPreOp/isPostOp`, `makePreOp/makePostOp`, `modifiesOp`, and string conversion helpers.
- Dependencies/integration: shared by parser, disassembler, asm printer, and instruction selection.
- Risks/study notes: shift ops are represented as “special” encodings plus distinct logical values, so lowering/printing must respect `getAluOp` rather than raw enum identity.
