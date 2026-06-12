# Research: sources/llvm-project/bolt/lib/Core/BinarySection.cpp

## Purpose
`BinarySection.cpp` implements behavior for BOLT's `BinarySection` abstraction: section hashing, data emission with relocations, output writing, pending relocation patching, section printing, data reordering, and ELF note encoding. It is the section-level counterpart to `BinaryFunction` and `BinaryEmitter`, handling raw bytes and relocation records for non-code and reordered data sections.

## Important APIs/Data Structures
- `BinarySection::hash(const BinaryData &, std::map<const BinaryData *, uint64_t> &) const`: recursively hashes a `BinaryData` object using size, section name, contents, and relocation targets.
- `BinarySection::emitAsData(MCStreamer &, const Twine &) const`: streams section bytes into an ELF section, applying relocations inline.
- `BinarySection::write(raw_ostream &) const`: writes output contents and zero-padding to a raw stream.
- `BinarySection::flushPendingRelocations(raw_pwrite_stream &, SymbolResolverFuncTy)`: applies pending relocations and binary patches directly to output file offsets.
- `BinarySection::reorderRelocations(bool) const` and `BinarySection::reorderContents(const std::vector<BinaryData *> &, bool)`: remap data contents and relocation offsets after data reordering.
- `BinarySection::encodeELFNote(StringRef NameStr, StringRef DescStr, uint32_t Type)`: builds a correctly padded ELF note payload.
- Important fields include `Relocations`, `PendingRelocations`, `Patches`, `Contents`, `OutputContents`, `OutputSize`, section address/file offsets, ELF type/flags, allocation/writable/TLS/virtual flags, and `IsReordered`.

## Control Flow
`emitAsData` chooses finalized output contents or original contents, creates/switches to the target ELF section, emits alignment, optionally labels hot reordered data, and then either streams bytes directly or walks relocations in offset order. For each relocation group sharing an offset, it emits intervening bytes, skips undefined temporary symbols, emits relocation expressions through `Relocation::emit`, and finally emits trailing bytes.

`flushPendingRelocations` first writes explicit binary patches. It then computes the file offset to patch from section allocation status, resolves each relocation symbol, checks optional relocation overflow, encodes the value according to relocation type and address, writes it at the section file offset, clears pending relocations, and reports skipped optional relocations under verbosity.

`reorderRelocations` maps existing relocation addresses through their containing atomic `BinaryData` root. It skips data that is not moved when not in-place and skips jump tables. Each kept relocation receives a new output offset based on the target binary data output offset.

`reorderContents` marks the section reordered, replaces relocations with reordered relocations, writes each moveable atomic `BinaryData` object at its assigned output offset with zero fill between objects, and adds a phony relocation if none remain to force LLVM to recognize/map the section. It then replaces contents/output contents with the newly allocated byte buffer.

## Dependencies
- Depends on `BinarySection.h`, `BinaryContext`, `BinaryData`, `Relocation`, and utility clearing/allocation helpers.
- Uses LLVM `MCStreamer`, `MCSectionELF`, command-line options, and raw stream APIs.
- Consumes global options `HotData`, `PrintRelocations`, and `Verbosity`.
- Called from `BinaryEmitter.cpp` for section emission and from output writing/linking paths for patching pending relocations.

## Integration Points
- `BinaryEmitter::emitDataSections` delegates relocated section output to `emitAsData` and then clears relocations.
- `BinaryFunction::scanExternalRefs` can add pending relocations to a function's origin section, later flushed here.
- Data-reordering passes provide `BinaryData` output order to `reorderContents`, which updates both bytes and relocation offsets for final emission.
- Hashing supports data identity/comparison while following relocation references to other `BinaryData` entries through `BinaryContext`.

## Risks
- `hash` advances the relocation iterator before slicing to `Begin->Offset`; this depends on iterator validity and relocation ordering, so off-by-one mistakes around end iterators would be dangerous.
- Relocation emission skips groups with undefined temporary symbols without advancing emitted bytes for that relocation payload, so correctness depends on those symbols truly representing ignorable placeholders.
- Pending relocation patching must choose input vs output file offset based on allocation status; using the wrong offset would patch unrelated file bytes.
- Optional relocation overflow is silently skipped except for verbosity reporting; this is intentional but can leave a reference unpatched if optionality is overused.
- Reordered contents rely on `BinaryData` being atomic, moveable, and having valid output offsets/sizes. Assertions catch many invariant violations only in debug builds.

## Test/Build Signals
- Built into `LLVMBOLTCore`.
- Test signals include correct emission of data sections with and without relocations, hot-data start/end labels for reordered data, valid pending relocation patching in output binaries, stable data hashes for relocated objects, and correct ELF note padding.
- Targeted tests should cover composed relocations at the same offset, optional out-of-range relocations, reordered data with no relocations, allocatable vs non-allocatable section file offsets, and printing with `--print-relocations`.
