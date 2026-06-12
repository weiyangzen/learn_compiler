# Research: sources/llvm-project/lld/COFF/Chunks.h

## Purpose

`Chunks.h` defines the central unit of COFF output layout: `Chunk`. A chunk is any byte range that may occupy output image space, whether it came from an input section, was synthesized by the linker, contains zero-fill storage, or represents support tables such as relocations, import thunks, ARM64EC metadata, and MinGW pseudo relocations. The file is mostly an interface and data model layer consumed by the COFF writer, symbol table, garbage collector, ICF, import/export generation, and architecture-specific relocation code.

## Important APIs and data structures

- `Chunk` stores common layout state: kind, data/no-data bit, log2 alignment, output section index, and RVA. It provides faux-virtual dispatch helpers for `getSize`, `writeTo`, `getOutputCharacteristics`, `getSectionName`, `getBaserels`, `getDebugName`, `getMachine`, and ARM64EC range classification.
- `NonSectionChunk` is the virtual base for linker-created chunks. `NonSectionCodeChunk` specializes it for readable/executable synthesized code.
- `SectionChunk` models a COFF input section, including contents, relocations, section header, COMDAT leader symbol, checksum, liveness, ICF replacement, associative children, relocation application helpers for x64/x86/ARM/ARM64, debug-section identification, and debug magic consumption.
- `SectionChunkEC` extends `SectionChunk` with an ARM64EC entry thunk pointer.
- `MergeChunk` aggregates string-literal sections and uses `llvm::StringTableBuilder` to tail-merge strings into `.rdata`.
- `CommonChunk`, `StringChunk`, `EmptyChunk`, and `AbsolutePointerChunk` cover common symbols, synthesized strings, zero-sized placement anchors, and pointer-sized constants.
- Import and branch helpers include `ImportThunkChunk` variants for x64/x86/ARM/ARM64/ARM64EC, `RangeExtensionThunkARM`, `RangeExtensionThunkARM64`, and `SameAddressThunkARM64EC`.
- Metadata/table chunks include `RVATableChunk`, `RVAFlagTableChunk`, `BaserelChunk`, `ECCodeMapChunk`, `CHPECodeRangesChunk`, `CHPERedirectionChunk`, `DynamicRelocsChunk`, and `PseudoRelocTableChunk`.
- `Baserel`, `RuntimePseudoReloc`, `ChunkAndOffset`, `SymbolRVASet`, `Arm64XRelocVal`, and `Arm64XDynamicRelocEntry` are small data structures used by generated tables.
- `applyMOV32T`, `applyBranch24T`, `applyArm64Addr`, `applyArm64Imm`, and `applyArm64Branch26` declare architecture patching helpers implemented elsewhere.

## Control flow

The writer and linker-created table builders construct concrete `Chunk` subclasses, assign alignments and RVAs, and later call `writeTo` once addresses are stable. Input object processing creates `SectionChunk` instances; symbol resolution and garbage collection mark `live` chunks and COMDAT relationships; ICF may replace one `SectionChunk` with another through its replacement pointer. During emission, `Chunk` inline methods dispatch to either `SectionChunk` implementations or `NonSectionChunk` virtual methods without making every chunk fully virtual.

Relocation processing is centered in `SectionChunk`: relocations can be sorted, subsections can be written and relocated, and machine-specific relocation methods apply final addresses using symbol and output section state. Base relocation collection uses `getBaserels` across both input sections and synthesized chunks. ARM/ARM64 range-extension thunks and ARM64EC same-address thunks are represented as chunks so they participate in normal layout and code range reporting.

## Dependencies

This header depends on `Config.h`, `InputFiles.h`, LLVM ADTs, `StringTableBuilder`, COFF object definitions, and Windows machine flag helpers. It forward-declares several linker types, including `Defined`, `DefinedImportData`, `ObjFile`, `OutputSection`, `RuntimePseudoReloc`, and `Symbol`, keeping the header usable across writer, driver, import table, and symbol code.

## Integration points

- `DLL.cpp` uses import thunk and generic chunk classes to build `.idata`, delay-load, auxiliary IAT, and export table contents.
- The writer relies on `getSize`, `getAlignment`, `getOutputCharacteristics`, `getSectionName`, and `writeTo` to place chunks into output sections and serialize them.
- Garbage collection and ICF use `SectionChunk::live`, associative COMDAT child iteration, `keepUnique`, `checksum`, and replacement state.
- Control Flow Guard, SafeSEH, and EH continuation metadata use `RVATableChunk` and `RVAFlagTableChunk`.
- ARM64EC/ARM64X support uses `getArm64ECRangeType`, entry thunk accessors, EC code map chunks, export thunks, redirection chunks, and dynamic relocation chunks.
- MinGW auto-import uses `RuntimePseudoReloc` and `PseudoRelocTableChunk`.

## Risks

The file encodes many cross-cutting assumptions in compact interfaces: RVAs are stored as 32-bit values even though setters accept 64-bit values; alignment is capped at `Log2MaxSectionAlignment`; faux-virtual dispatch depends on correct `Kind` classification; and section/debug identification relies on exact COFF section naming conventions. Architecture thunks and relocation helpers are tightly coupled to instruction encodings and machine types, so adding or changing a target requires careful updates to chunk sizes, alignments, base relocations, and range checks. ARM64EC and ARM64X behavior is especially sensitive because native and EC views can require matching addresses, dynamic relocations, and auxiliary import table entries.

## Test/build signals

Useful validation signals include COFF linker tests that inspect output section layout, import thunk bytes, relocation records, SafeSEH/CFG tables, MinGW pseudo relocation tables, ICF behavior, COMDAT association behavior, and ARM64EC/ARM64X metadata. Build failures in users of `Chunks.h` often indicate interface drift because the header is included by multiple COFF subsystems. Runtime-style tests should check final PE bytes and RVAs rather than only symbol presence, since most chunk bugs manifest as wrong layout, relocation, or machine-code patching.
