# Research: sources/llvm-project/llvm/include/llvm/CodeGen/GCMetadataPrinter.h

Source group: `group-006170-a005512941d0`
Grouped report: `Docs/researches/groups/group-006170-a005512941d0_research.md`

## `sources/llvm-project/llvm/include/llvm/CodeGen/GCMetadataPrinter.h`
- Purpose: abstract plugin interface for emitting GC metadata tables as assembly.
- Important symbols: `GCMetadataPrinterRegistry` registers implementations; `GCMetadataPrinter` holds a `GCStrategy *` set by `AsmPrinter` and offers `beginAssembly`, `finishAssembly`, and optional custom `emitStackMaps`.
- Dependencies/integration: consumed by `AsmPrinter`; decouples GC strategy logic from asm-writing support and JIT link requirements.
- Risks/study notes: ownership/setup is internal to `AsmPrinter`; subclasses rely on `getStrategy()` after that injection, so construction-time assumptions should stay minimal.
