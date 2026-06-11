# Research: sources/llvm-project/llvm/lib/ObjCopy/ELF/ELFObject.cpp

Source group: `group-006365-e54099ea5cc3`
Grouped report: `Docs/researches/groups/group-006365-e54099ea5cc3_research.md`

## `sources/llvm-project/llvm/lib/ObjCopy/ELF/ELFObject.cpp`
- Purpose: implementation of the ELF in-memory object model, readers/builders, layout logic, and concrete writers for ELF, raw binary, Intel HEX, and SREC.
- Important symbols/config:
  - Core writers: `ELFWriter<ELFT>`, `BinaryWriter`, `IHexWriter`, `SRECWriter`.
  - Reader/builders: `ELFReader`, `BinaryReader`, `IHexReader`, `ELFBuilder<ELFT>`, `BinaryELFBuilder`, `IHexELFBuilder`.
  - Section/symbol mechanics: `SymbolTableSection`, `RelocationSection`, `GroupSection`, `SectionIndexSection`, `CompressedSection`, `DecompressedSection`.
  - Layout functions: `layoutSegments`, `layoutSections`, `layoutSectionsForOnlyKeepDebug`, `layoutSegmentsForOnlyKeepDebug`.
- Dependencies/integration:
  - Implements the types declared in `ELFObject.h`.
  - `ELFObjcopy.cpp` mutates `Object`; this file makes those mutations serializable and valid again.
  - Uses LLVM ELF parsing (`ELFFile`, `ELFObjectFile`) and compression support.
- ABI/binary-tooling details:
  - Handles `SHT_SYMTAB_SHNDX` large-index tables, compressed debug sections, CREL encoding, relocation serialization, and special ELF header corner cases (`e_shnum==0`, `e_shstrndx==SHN_XINDEX`).
  - `BinaryELFBuilder` synthesizes `_binary_<file>_{start,end,size}` symbols for raw binaries.
  - Intel HEX/SREC writers compute address records and checksums explicitly.
- Risks:
  - Sections inside segments are “effectively immutable” for normal section-data writing; updates are patched via segment-relative copies.
  - `setParentSegment`/segment ordering is quadratic and assumption-heavy.
  - Large-index handling and section index table removal/addition are easy places for regressions.
  - `--only-keep-debug` has its own layout path, so bugs can diverge from normal ELF layout behavior.
- Study notes:
  - `ELFWriter::finalize()` is the key normalization pass before bytes are emitted.
  - `Object::removeSections()` is the central integrity gate: it updates references, validates removals, and preserves removed sections for later zeroing.
  - For format-specific behavior, compare `ELFSectionWriter`, `BinarySectionWriter`, `IHexSectionWriterBase`, and `SRECSectionWriterBase`.
