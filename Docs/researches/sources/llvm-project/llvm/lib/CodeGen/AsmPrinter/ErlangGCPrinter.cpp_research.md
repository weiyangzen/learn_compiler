# Research: sources/llvm-project/llvm/lib/CodeGen/AsmPrinter/ErlangGCPrinter.cpp

Source group: `group-006273-988da98cce3d`
Grouped report: `Docs/researches/groups/group-006273-988da98cce3d_research.md`

## `sources/llvm-project/llvm/lib/CodeGen/AsmPrinter/ErlangGCPrinter.cpp`
- Purpose: emits Erlang/OTP-specific GC metadata into a custom ELF `.note.gc` section.
- Important symbols: `ErlangGCPrinter::finishAssembly` iterates `GCModuleInfo`, filters by GC strategy name, and emits a compact frametable layout: safepoint count, safepoint PCs, frame size in words, stack arity, live-root count, and live-root stack offsets.
- Dependencies/configuration: depends on `GCMetadata`, `GCMetadataPrinter`, `BuiltinGCs`, `AsmPrinter`, ELF section creation, and module pointer size. Calling convention assumptions are embedded in `RegisteredArgs = 5` for 32-bit and `6` for 64-bit.
- Integration role: backend plugin registered under `"erlang"` so GC-aware codegen can dump runtime-readable metadata during assembly finalization.
- Risks/study notes: emitted format is target-word-size-sensitive and assumes stable Erlang runtime expectations; stack arity logic is ABI-specific and not abstracted; only the first safepoint’s live-set metadata is used for per-function stack invariants.
