# Research: sources/llvm-project/lld/COFF/LTO.cpp

## Purpose
`LTO.cpp` bridges COFF linking and LLVM LTO. It configures LLVM's LTO engine, supplies per-symbol resolutions for bitcode inputs, runs regular/Thin/Distributed ThinLTO backends, manages caching/index-only modes, saves temporaries, and turns generated native object buffers back into `ObjFile` inputs.

## Important APIs and Data Structures
The central class is `BitcodeCompiler`, with methods `createConfig`, `add`, `compile`, `getThinLTOOutputFile`, and `setBitcodeLibFuncs`. It owns an `llvm::lto::LTO` or `DTLTO` object, per-task in-memory buffers, optional memory-buffer files from cache/remote compilers, filenames, an index file, and `thinIndices`.

## Control Flow
Construction selects a ThinLTO backend: distributed, index-only writer, or in-process. `createConfig` maps linker configuration to LTO codegen, optimization, diagnostics, emit kind, PGO, vectorization, save-temps, and time-trace settings. `add` walks each bitcode symbol, marks prevailing definitions, visibility to regular objects, and linker-redefined wrapping state, then passes resolutions to LLVM LTO. `compile` runs LTO, emits placeholder index files for modules without indexes, returns early for index-only mode, prunes caches, saves requested outputs, and creates `ObjFile` instances for generated native object buffers.

## Dependencies
This file depends on LLVM LTO, DTLTO, bitcode writing, codegen target options, caching, filesystem helpers, LLD argument/config helpers, `InputFiles`, `Symbols`, and `COFFLinkerContext`.

## Integration Points
`BitcodeFile` instances from `InputFiles.cpp` are added here. Returned native `ObjFile`s re-enter the normal COFF object pipeline. LTO symbol-resolution decisions interact with GC roots, wrapping from `MinGW.cpp`, import symbols, ThinLTO cache/index artifacts, `/lldemit`, and PDB determinism through generated object names.

## Risks
Symbol resolution is subtle: prevailing definitions are temporarily undefined after being handed to LTO, `__imp_` retention and wrap no-inline behavior protect later linker semantics. ThinLTO requires unique and deterministic module names. Cache or distributed backends can provide buffers through different paths, but PDB determinism requires copying by buffer/name rather than reusing arbitrary memory-buffer identifiers. Index-only mode exits without native objects by design.

## Test and Build Signals
Important tests include regular LTO, ThinLTO, index-only outputs, prefix/suffix replacement, cache pruning, save-temps, `/lldemit:llvm` and assembly emission, wrapped symbols, imported symbols from bitcode, and distributed ThinLTO configuration. Build signals follow LLVM LTO API changes.

