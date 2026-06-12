# Research: sources/llvm-project/lld/ELF/OutputSections.cpp

## Purpose

This file implements ELF output-section assembly and writing. It turns recorded input sections and linker-script commands into final `OutputSection` contents, validates and merges section attributes, handles mergeable synthetic sections, writes ELF section headers and bytes, performs optional debug/general section compression, finalizes relocation-section metadata, converts non-alloc relocation output to CREL, and supplies sorting/filler helpers.

## Important APIs/Data Structures

The main implementation target is `OutputSection`. Key operations are:

- `getPhdrFlags`, `getLMA`, and `writeHeaderTo` for ELF metadata.
- `recordSection` and `commitSection` for staging and committing input sections.
- `finalizeInputSections` for replacing mergeable input sections with merge synthetic sections and committing final inputs.
- `maybeCompress` and `writeTo` for content generation.
- `finalizeNonAllocCrel` and `finalize` for relocation-section metadata and CREL conversion.
- `sort`, `sortInitFini`, `sortCtorsDtors`, `getFiller`, and `checkDynRelAddends` for layout support and validation.

Local helpers include type-merge checks, synthetic merge-section creation, filler/NOP writing, compression shard routines, CREL encoding, SHT_GROUP finalization, constructor priority ordering, and flattened input-section collection.

## Control Flow

Input sections are first recorded into `InputSectionDescription::sectionBases`. During `finalizeInputSections`, mergeable live sections are grouped into `MergeSyntheticSection` instances and non-merge sections are moved to `sections`; each final `InputSection` is committed to update type, flags, alignment, and entry size. Later, `finalize` fills section-link metadata for `SHF_LINK_ORDER`, `SHT_GROUP`, and static relocation sections, and may precompute non-alloc CREL contents.

`maybeCompress` writes an uncompressed temporary buffer through `writeTo`, compresses 1 MiB shards with zlib or zstd when enabled, and only keeps the compressed representation if it is smaller. `writeTo` skips `SHT_NOBITS`, emits precomputed CREL or compressed content when present, otherwise writes input sections and fills gaps. If byte commands are present, section content is written first and byte-command values overwrite it serially; otherwise input content is written through parallel tasks.

## Dependencies

This file includes configuration, input files, linker script definitions, symbols, synthetic sections, target hooks, lld array/memory helpers, DWARF constants, LLVM compression configuration, compression libraries, LEB128, parallelism, paths, and time profiling. Within the listed subset it implements `OutputSections.h`, consumes linker-script command structures produced by `ScriptParser.cpp`, and provides functions used by relocation/thunk code in `Relocations.cpp`.

## Integration Points

The file connects layout decisions to final bytes. Script parser fields such as address expressions, fillers, PHDRs, memory regions, section classes, and byte commands are honored here. Relocation handling integrates through relocation output sections, CREL conversion, `--emit-relocs`, and dynamic relocation addend checks. Target integration appears in trap/NOP fill, BE8 conversion, architecture-specific flags, and implicit addend validation.

## Risks

Section type merging is subtle: linker scripts may merge unlike input types into `SHT_PROGBITS`, but explicitly set types and incompatible flags require diagnostics. CREL conversion currently rejects `SHT_REL` conversion. Compression rewrites size, alignment, flags, and write path; callers must not assume original offsets survive. Parallel writes rely on non-overlapping output sections; scripts that permit overlaps can produce nondeterministic output after diagnostics are suppressed. `SHT_NOBITS`, PPC synthetic sections, and architecture-specific filler rules require special handling.

## Test/Build Signals

Explicit template instantiations cover all ELF endianness/word-size variants for header writing, section writing, and compression. Behavioral tests should cover mixed section types, mergeable strings/data, linker-script fillers and byte commands, `.ctors`/`.dtors` and init/fini sorting, `SHT_GROUP`, `SHF_LINK_ORDER`, `--compress-debug-sections`, `--compress-sections`, `--emit-relocs`, CREL output, BE8 executable sections, NOBITS handling, and `--check-dynamic-relocations`.
