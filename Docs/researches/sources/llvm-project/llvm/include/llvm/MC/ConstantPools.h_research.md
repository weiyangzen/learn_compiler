# Research: sources/llvm-project/llvm/include/llvm/MC/ConstantPools.h

Source group: `group-006220-9133c107aaad`
Grouped report: `Docs/researches/groups/group-006220-9133c107aaad_research.md`

## `sources/llvm-project/llvm/include/llvm/MC/ConstantPools.h`
Purpose: models assembler-generated constant pools, especially for pseudo-instructions like ARM-style `ldr` literals. Important symbols: `ConstantPoolEntry`, per-section `ConstantPool`, cache maps for deduplicating literal/symbol entries, and `AssemblerConstantPools` for deterministic per-section management. Dependencies: `MCExpr`, `MCSymbolRefExpr`, `MCStreamer`, `MCSection`, `MCContext`, `MapVector`, `SMLoc`. Integration role: parser/streamer layer inserts constant-pool references during assembly, then emits pool contents later per section. Risks/study notes: deterministic section iteration depends on `MapVector`; cache invalidation is explicit (`clearCache*`), so section changes or emission boundaries matter for correctness.
