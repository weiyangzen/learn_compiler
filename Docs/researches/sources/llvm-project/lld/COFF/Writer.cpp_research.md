# Research: sources/llvm-project/lld/COFF/Writer.cpp

## Purpose
Implements COFF/PE output generation. It transforms resolved symbols and input chunks into PE sections, data directories, import/export/debug/security metadata, relocation tables, symbol/string tables, checksums, build IDs, optional PDB references, and finally commits the executable or DLL image.

## Important APIs/Data Structures
The public entry is `lld::coff::writeResult(COFFLinkerContext &)`, which constructs an internal `Writer` and calls `run`. Local chunk classes include `DebugDirectoryChunk`, `CVDebugRecordChunk`, and `ExtendedDllCharacteristicsChunk`. `PartialSectionKey` indexes grouped partial sections. `ChunkRange` tracks first/last chunk ranges, especially `.pdata`.

`Writer` owns output buffer state, `partialSections`, string and symbol tables, import/delay-import contents, data-directory boundaries, debug records, file/header sizes, output section pointers, `.pdata` ranges, ARM64EC code maps/export thunks, TLS/load-config state, and the linker context. Major methods cover section creation, import/export synthesis, thunk insertion, section merging/sorting, address assignment, header writing, SEH/CFG/CHPE metadata, pseudo-relocs, symbol table creation, base relocations, load config patching, section writing, build ID generation, checksum generation, and summary printing.

## Control Flow
`Writer::run` is the high-level pipeline: compute DOS/header-dependent sizes, create import tables, create and bin sections, append import thunks, create misc debug/security/runtime chunks, create exports, merge and sort sections, append ARM64EC import tables, create dynamic relocations, remove unused/empty sections, lay out sections, finalize addresses and range-extension thunks, assign section indices, set permissions and EC symbols, create symbol/string tables, open the output file, write headers and sections, patch load config/TLS/exception tables, optionally create a PDB, write build IDs/maps/checksum, print summary, and commit the buffer.

Address assignment computes header size, file size, section RVAs, raw sizes, and image size. For ARM/ARM64 branch range failures, `finalizeAddresses` iterates thunk creation and verification with expanding margins. Header writing emits DOS/PE/COFF headers, optional header fields, data directories, section headers, and optional COFF symbol/string tables.

## Dependencies
The file depends on nearly all COFF backend components: chunks, context, config, DLL/import/export builders, input files, maps, PDB, symbol table/classes, common error/memory/timer helpers, LLVM COFF constants, `FileOutputBuffer`, string tables, parallel algorithms, time profiling, random/hash support, and endian helpers.

## Integration Points
It consumes `ctx.driver.getChunks()`, `ctx.objFileInstances`, import files, merge chunks, symbol tables, exports, load-config symbols, dynamic relocations, and configuration options. It updates output-section ownership in the context, replaces symbols with synthetic table chunks, feeds section-table/build-ID information to PDB creation, writes map files, and commits through `FileOutputBuffer`.

## Risks
The pipeline is highly order-sensitive: import thunks must precede CFG tables; section merging precedes address assignment; dynamic reloc sizes and CHPE metadata require post-layout patching; PDB creation must happen before synthetic build ID finalization. Branch thunk convergence has a hard pass limit. Long section-name handling deliberately differs for discardable and mapped sections. Parallel section writing assumes chunks write to disjoint buffers. ARM64EC/ARM64X metadata combines native and EC sections and is sensitive to chunk ordering, `.pdata` ranges, and dynamic relocation patch offsets.

## Test/Build Signals
Critical tests include PE header/data directory checks, imports/delay-loads, exports, section merging/order, `/order` and call-graph ordering, base relocations, `.pdata` sorting, CFG/EHCont/SEH tables, MinGW pseudo-relocs and ctor/dtor sentinels, PDB/build ID/repro timestamps, checksum output, ARM/ARM64 thunk range tests, ARM64EC/ARM64X hybrid metadata, and symbol/string table output. Build signals include changes in chunk interfaces, COFF constants, PDB creation signatures, and context fields.
