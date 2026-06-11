# Research: sources/llvm-project/llvm/lib/DWP/DWP.cpp

Source group: `group-006320-f05a437e33eb`
Grouped report: `Docs/researches/groups/group-006320-f05a437e33eb_research.md`

## `sources/llvm-project/llvm/lib/DWP/DWP.cpp`
Implements the split-DWARF package merger, including parsing `.dwo`/`.dwp` inputs, copying or remapping debug sections, building CU/TU indexes, handling compressed sections, and writing ELF/WASM output through `DWPWriter`. Important symbols include `parseInfoSectionUnitHeader`, `getCUIdentifiers`, `writeStringsAndOffsets`, `writeIndex`, `handleSection`, `write`, `DWPWriter::writeELF`, and `DWPWriter::writeWASM`; configuration knobs include `OnCuIndexOverflow` and `Dwarf64StrOffsetsPromotion`. Dependencies are extensive: DWARF section/index types, object-file APIs, decompression, endian/data extractors, string pooling, and `ELFWriter`. Integration role: this is the high-level DWP packaging pipeline and output backend selector; risks are large-section overflow handling, duplicate DWO-ID detection, mixed-version rejection, zero-copy lifetime dependence on input object buffers, and delicate `.debug_str_offsets` DWARF32-to-64 promotion logic. Study notes: break it into phases: input scan, string remap, contribution accounting, CU/TU index construction, then final object emission.
