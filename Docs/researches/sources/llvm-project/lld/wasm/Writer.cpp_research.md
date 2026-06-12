# Research: sources/llvm-project/lld/wasm/Writer.cpp

## Purpose
Implements the main wasm lld writer pipeline that turns resolved inputs and synthetic linker state into the final WebAssembly binary. It handles memory layout, output segment construction, import/export/type calculation, synthetic init functions, relocation scanning, section ordering, build-id writing, map-file output, and file commit.

## Important APIs/Data Structures
- Private `Writer` owns output sections, data segments, custom section mapping, file buffer, wasm header, init functions, and command export wrapper name storage.
- Key methods include `run`, `layoutMemory`, `createOutputSegments`, `calculateImports`, `assignIndexes`, `calculateTypes`, `calculateExports`, `addSections`, `finalizeSections`, `writeSections`, and synthetic function builders.
- Helper routines handle build-id hashing/UUIDs, start/stop symbols, indirect table finalization, relocation scanning, and passive memory initialization.

## Control Flow
`writeResult` constructs `Writer` and calls `run`. The pipeline creates output data segments and synthetic sections, lays out memory, processes requested exports, populates target features, optionally combines PIC data segments, creates post-layout sections, computes imports, scans relocations, finalizes indirect table limits, creates synthetic init/relocation functions, assigns indexes, calculates constructors, emits function bodies, checks errors, calculates types/exports/custom sections/symtab, checks feature compatibility, orders sections, creates/finalizes the wasm header and sections, writes map/output bytes in parallel, patches build ID, and commits the file.

## Dependencies
Depends on most wasm lld local modules: config, input chunks/elements, output sections/segments, map files, relocations, symbol table, synthetic sections, and writer utilities. Uses LLVM support for file buffers, parallel loops, SHA1, xxhash, RNG, formatting, and wasm constants.

## Integration Points
This is the integration hub for wasm linking. It consumes `ctx`, `symtab`, object files, synthetic symbols/functions/globals, and arguments; populates `out`; emits `CodeSection`/`DataSection`; invokes map-file writing; and calls low-level encoding helpers. It coordinates with dynamic linking, relocatable output, shared memory, TLS, command exports, constructor/destructor conventions, target features, and custom sections.

## Risks
Many phases depend on precise ordering. PIC without extended-const requires segment combining. Shared memory requires passive initialization, atomic flag handling, and TLS initialization. Import decisions change index spaces. Errors before final section calculation must stop output. Generated wasm instruction streams are hand-encoded, so opcode/local/index mistakes can validate poorly. Build-id hashing depends on writing placeholder bytes before patching.

## Test/Build Signals
Relevant signals are wasm lld test suites for executable, shared, relocatable, PIC, memory64, shared-memory, TLS, constructor, custom-section, export-wrapper, feature-check, build-id, and map-file behavior. Compilation also catches missing local APIs, while wasm validation catches generated instruction or section-order mistakes.
