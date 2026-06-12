# Research: sources/llvm-project/lld/ELF/InputSection.h

## Purpose
`InputSection.h` declares the section model used by lld's ELF backend. It abstracts regular input sections, mergeable sections, `.eh_frame` sections, synthetic output-backed sections, and temporary spill placeholders while preserving enough ELF metadata to compute output offsets, virtual addresses, relocations, liveness, and linker-script placement.

## Important APIs/Data Structures
- `RelsOrRelas<ELFT>` and `invokeOnRelocs` normalize REL, RELA, and CREL relocation access.
- `SectionBase` is the root for all section-like objects. It stores file pointer, name, ELF header fields, `Kind`, liveness partition, and exposes `getOffset`, `getVA`, and `getOutputSection`.
- `InputSectionBase` extends `SectionBase` for input-backed sections. It stores content pointer/size, compression state, parent pointer, relocation section index, relocation vector, dependent sections, section-group links, and flags such as `bss`, `decodedCrel`, `keepUnique`, and `nopFiller`.
- `RelaxAux`, `SymbolAnchor`, and the `jumpInstrMod`/`relaxAux`/`compressedSize` union support target relaxation, basic block jump rewriting, and compressed content.
- `SectionPiece` and `MergeInputSection` model splittable SHF_MERGE content with per-piece liveness and output offsets.
- `EhSectionPiece` and `EhInputSection` model `.eh_frame` CIE/FDE pieces with preprocessed relocations.
- `InputSection` represents directly output-concatenated sections and declares relocation copying, allocation/non-allocation relocation application, ICF replacement state, `outSecOff`, and static `discarded`.
- `PotentialSpillSection` is a linker-script non-contiguous region placeholder; `SyntheticSection` is the base for linker-created sections.

## Control Flow
Object parsing constructs `InputSectionBase` subtypes from ELF section headers. Merge sections later split into `SectionPiece` records, EH-frame sections split into CIE/FDE records, and regular sections enter output section descriptions. Address assignment sets `InputSection::outSecOff`; relocation and writing code then uses `getVA`, `getOffset`, and `getRelocTargetVA` to patch bytes. Garbage collection toggles `partition` and merge-piece `live` bits. Linker script spill handling temporarily inserts `PotentialSpillSection` instances and later removes or replaces them.

## Dependencies
The header depends on lld configuration, relocation definitions, memory helpers, LLVM ELF types, cached hashes, string helpers, dense sets, and tiny pointer vectors. It forwards `InputFile`, `Symbol`, `Defined`, `OutputSection`, and `SyntheticSection` relationships that are implemented across input parsing, target relocation code, linker scripts, writer, ICF, thunking, and garbage collection.

## Integration Points
`InputFiles.h` owns vectors of `InputSectionBase *`; `LinkerScript` assigns parents and offsets; `MarkLive` reads relocations and mutates liveness; `MapFile` prints section and piece layout; target backends use `relocations`, relaxation metadata, and `getRelocTargetVA`; writer code calls `InputSection::writeTo`; synthetic sections subclass `SyntheticSection` and participate as regular input sections under output sections.

## Risks
The section hierarchy uses compact storage, raw content pointers, bitfields, and reinterpret casts for performance. Incorrect dynamic kind assumptions can trip casts or silently compute wrong offsets. Compressed sections mutate content lazily. Merge-section offset pre-resolution encodes indexes in high bits and requires careful masking. CREL decoding can cache a decoded relocation section into the owning file's section array. Liveness is stored in `partition`, so code that assumes partitions rather than live/dead semantics may interact poorly with GC.

## Test/Build Signals
Important signals include ELF32/ELF64 little/big-endian template builds, relocation copy tests for `-r` and `--emit-relocs`, compressed debug section tests, SHF_MERGE string/data merging tests, `.eh_frame` GC/ICF tests, linker-script `SUBALIGN` and non-contiguous region tests, split-stack tests, RISC-V/LoongArch relaxation tests, and ICF replacement tests.
