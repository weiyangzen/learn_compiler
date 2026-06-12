# Research: sources/llvm-project/lld/COFF/Driver.h

## Purpose

`Driver.h` declares the COFF linker driver interfaces and option identifiers. It defines the argument parser wrapper, parsed directive result type, the main `LinkerDriver` class, and the generated `OPT_*` enum used to interpret `Options.inc`.

## Important APIs and data structures

- `COFFOptTable` derives from `llvm::opt::GenericOptTable` and provides COFF option-table construction.
- `ParsedDirectives` contains fast-path vectors for `/export`, `/include`, and `/exclude` directive payloads plus a normal `InputArgList` for other directive options.
- `ArgParser` owns command-line parsing helpers: `parse(ArrayRef<const char *>)`, `parse(StringRef)`, `parseDirectives`, `addLINK`, and tokenization.
- `LinkerDriver` exposes `linkerMain`, `addFile`, `addClangLibSearchPaths`, `enqueueArchiveMember`, `enqueuePDB`, `takeBuffer`, `enqueuePath`, `getChunks`, `tar`, and `pullArm64ECIcallHelper`.
- `InputOpt` distinguishes ordinary inputs, default libraries, and whole archives.
- Private driver methods cover file/lib lookup, sysroot detection, machine setup, architecture queries, image base defaults, symbol decoration checks, map/import-library naming, repro recording, import-library creation, directive parsing, order/call-graph/PDB-alt-path parsing, library search path setup, resource conversion, MinGW auto-export, archive buffer handling, task queue execution, and ARM64EC export thunk creation.
- DriverUtils-defined parsers cover help, numeric/version/subsystem parsing, guard flags, section/merge/layout parsing, DOS stubs, function padding, dependent-load flags, manifests, UAC, swaprun, manifest XML/resource creation, export parsing, fail-if-mismatch, and `.res` to COFF conversion.
- The `OPT_*` enum is generated from `Options.inc`.

## Control flow

Callers create a `LinkerDriver` with a `COFFLinkerContext` and call `linkerMain`. The driver uses `ArgParser` and `COFFOptTable` to parse options, populates configuration, enqueues input work, and runs deferred tasks. `enqueuePath` and archive-member methods feed buffers back into `addBuffer` and eventually `addFile`. Directive parsing is available to the resolver for `.drectve` sections after files are loaded. Private helpers structure the large `Driver.cpp` pipeline into search, parsing, conversion, and synthetic-symbol phases.

## Dependencies

The header includes `Config.h`, `SymbolTable.h`, LLD LLVM aliases, reproducer support, LLVM option parsing, archive/object COFF definitions, filesystem support, tar writer, MSVC path helpers, and standard memory/container headers. It forward-uses `InputFile`, `Archive`, `MemoryBuffer`, `ObjFile`, `Export`, `Chunk`, and many LLVM option types.

## Integration points

- `Driver.cpp` implements the declarations.
- `SymbolTable` uses `enqueueArchiveMember` and directive parsing behavior to lazily load archive members and process input directives.
- Reproducer support uses public `tar` and private repro helpers.
- Resource and manifest conversion produce buffers that re-enter normal COFF object processing.
- ARM64EC support uses `pullArm64ECIcallHelper`, `createECExportThunks`, and `maybeCreateECExportThunk`.
- `Options.inc` ties TableGen-generated option identifiers to switch handling in the driver.

## Risks

The class owns broad mutable state: search paths, visited files/libs, task queue, resource buffers, excluded symbols, sysroot paths, DIA path, repro file stream, and LTO completion flag. Misordering calls can lead to wrong search paths, duplicate loads, missing directives, or stale machine defaults. `StringRef` use in search paths and parsed options depends on stable storage. The public `tar` member exposes repro state directly. The split between `Driver.h` declarations and DriverUtils implementations means parser changes must keep option semantics synchronized with `Driver.cpp`.

## Test/build signals

Build failures catch missing `OPT_*` definitions or signature drift between `Driver.h`, `Driver.cpp`, and DriverUtils. Behavioral tests should cover argument parsing, `.drectve` parsing, archive lazy loading, default library handling, sysroot/MSVC search paths, resource conversion, manifest creation, export parsing, fail-if-mismatch, ARM64EC helper pulling, and repro file generation.
