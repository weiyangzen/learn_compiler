# Research: sources/llvm-project/llvm/lib/ObjCopy/ELF/ELFObject.h

Source group: `group-006365-e54099ea5cc3`
Grouped report: `Docs/researches/groups/group-006365-e54099ea5cc3_research.md`

## `sources/llvm-project/llvm/lib/ObjCopy/ELF/ELFObject.h`
- Purpose: declaration of the ELF objcopy object model and its visitor-based read/write/layout infrastructure.
- Important symbols/config:
  - Object graph: `Object`, `SectionBase`, `Segment`, `Symbol`, `SectionTableRef`.
  - Section subclasses: `Section`, `OwnedDataSection`, `StringTableSection`, `SymbolTableSection`, `RelocationSection`, `DynamicRelocationSection`, `GroupSection`, `SectionIndexSection`, `CompressedSection`, `DecompressedSection`, `GnuDebugLinkSection`.
  - I/O abstractions: `Reader`, `Writer`, `ELFWriter<ELFT>`, `BinaryWriter`, `IHexWriter`, `SRECWriter`.
  - Visitors: `SectionVisitor`, `MutableSectionVisitor`, `SectionWriter`, `ELFSectionSizer`.
- Dependencies/integration:
  - Bridges LLVM binary-format types (`ELF.h`, `ELFObjectFile.h`) with objcopy config (`CommonConfig.h`).
  - The visitor API is the extension point used by all concrete writers and sizing/layout passes.
- ABI/binary-tooling details:
  - `SymbolShndxType` models reserved ELF section indices.
  - `Object` tracks ELF header/program header pseudo-segments to keep headers from being overwritten during layout.
  - `allocSections()` and `isRelocatable()` drive output-format and stripping behavior.
- Risks:
  - Type identity often depends on `OriginalType`/`OriginalFlags`, not current mutated state; that is easy to misuse.
  - Many content references are shallow (`ArrayRef`, `StringRef`) and therefore depend on backing storage lifetime.
  - `addSection` mutates `MustBeRelocatable` based on section type, which changes later stripping/layout policy.
- Study notes:
  - The friend macro shows which writer/sizer classes are intended to touch internal section payload state.
  - `OwnedDataSection` is the main replacement vehicle when section data is rewritten out of line.
  - `RelocSectionWithSymtabBase` explains why relocation handling is split between regular and dynamic symbol-table cases.
