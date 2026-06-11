# Research: sources/llvm-project/llvm/lib/Bitcode/Writer/BitcodeWriter.cpp

Source group: `group-006266-e9f193e72cf2`
Grouped report: `Docs/researches/groups/group-006266-e9f193e72cf2_research.md`

## `sources/llvm-project/llvm/lib/Bitcode/Writer/BitcodeWriter.cpp`

Purpose: this is the main LLVM IR-to-bitcode serializer. It writes full module bitcode, ThinLTO per-module summaries, combined summary indexes, string/symbol tables, Darwin wrapper headers, and embedded bitcode/cmdline globals.

Important symbols/configuration:
- `cl::opt` flags control writer behavior: `IndexThreshold` (metadata lazy-load index cutoff), `FlushThreshold` (stream flushing), `CombinedIndexMemProfContext` (emit memprof context in combined index, debug-build biased), and `PreserveBitcodeUseListOrder`.
- Core writer classes split responsibilities:
  - `BitcodeWriterBase` for shared stream/version support.
  - `ModuleBitcodeWriterBase` for `Module`, `ValueEnumerator`, summary-index/value-id mapping.
  - `ModuleBitcodeWriter` for full module serialization.
  - `IndexBitcodeWriter` for combined ThinLTO index serialization.
  - `ThinLinkBitcodeWriter` for reduced per-module thin-link bitcode.
  - Public façade `BitcodeWriter`.
- Large helper surface manually encodes IR enums/flags into bitcode records: linkage, visibility, DLL storage, TLS mode, comdat kind, atomics, fast-math/overflow flags, attributes, constant ranges, memprof/callsite data.
- `writeBlockInfo()` defines the abbrev layout; the file-local enum values depend on this exact emission order.
- `writeModuleInfo()`, `writeConstants()`, `writeFunction()`, `writeModuleMetadata()`, `writePerModuleGlobalValueSummary()`, and `writeCombinedGlobalValueSummary()` are the main structural emission stages.

Dependencies:
- Heavy dependence on LLVM IR classes, `ValueEnumerator`, `BitstreamWriter`, `StringTableBuilder`, bitcode constants in `LLVMBitCodes.h`, summary/index types, memprof/radix-tree utilities, `irsymtab`, `TargetRegistry`, `Triple`, and `SHA1`.
- Reader compatibility is implicit: many record layouts are hand-packed to match `BitcodeReader` expectations, even when comments say writer-local constants need only be internally consistent.

Integration role:
- This file is the implementation behind public APIs such as `WriteBitcodeToFile`, `writeIndexToFile`, `writeThinLinkBitcodeToFile`, and `embedBitcodeInModule`.
- It sits on the boundary between in-memory IR/summary structures and all persisted LLVM bitcode artifacts, including special cases for Mach-O wrapping and embedded `.llvmbc`/`.llvmcmd` sections.

Risks:
- Very schema-sensitive: record field order, abbrev numbering, backpatched offsets, and relative value-id encoding must stay aligned with readers.
- Summary emission is strict about invariants; anonymous functions in summary paths trigger `report_fatal_error`.
- Symtab generation failures are intentionally swallowed, so malformed IR can still serialize but with degraded auxiliary data.
- Memprof/context handling differs by build mode and flags, which can create format/behavior divergence across builds.
- Several target/object-format paths end in `llvm_unreachable`, so unsupported formats fail hard rather than degrade.

Study notes:
- Read `ModuleBitcodeWriter::write()` first to understand emission order.
- Treat `ValueEnumerator` as the central state machine: type IDs, value IDs, metadata IDs, comdat IDs, and use-list preservation all flow through it.
- Separate “full module bitcode” from “summary/index bitcode”: they share helpers but write different block sets and payload density.
- The string table is accumulated during writing and emitted later; many records store string offsets/sizes rather than inline text.
