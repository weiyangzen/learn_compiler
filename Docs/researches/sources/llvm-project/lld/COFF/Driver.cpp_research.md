# Research: sources/llvm-project/lld/COFF/Driver.cpp

## Purpose

`Driver.cpp` implements the top-level COFF linker driver. It owns argument processing, context setup, input discovery, file loading, archive member scheduling, directive parsing, search path setup, machine inference, configuration population, import library creation, resource conversion, export handling, unresolved-symbol seeding, and the main transition from command-line options to linker pipeline execution.

## Important APIs and data structures

- `link` is the external entry point that creates `COFFLinkerContext`, sets streams/error behavior, runs `LinkerDriver::linkerMain`, and returns success based on error count.
- Diagnostic constructors `Log`, `Msg`, `Warn`, `Err`, `Fatal`, and `errCount` are implemented for `COFFSyncStream`.
- File input helpers include `createFutureForFile`, `addBuffer`, `addArchiveBuffer`, `addThinArchiveBuffer`, `enqueueArchiveMember`, `enqueuePath`, `takeBuffer`, and `addFile`.
- Search and environment helpers include `findFile`, `findFileIfNew`, `findLib`, `findLibMinGW`, `findLibIfNew`, `detectWinSysRoot`, `addWinSysRootLibSearchPaths`, `addClangLibSearchPaths`, and `addLibSearchPaths`.
- Option helpers include debug-type parsing, map file path selection, import-library path/name calculation, repro response creation, PDB alt-path parsing, order/call-graph parsing, and multiple DriverUtils-defined parsers declared in `Driver.h`.
- Work scheduling uses `taskQueue`, `enqueueTask`, and `run` to defer file creation/loading steps.
- `linkerMain` is the main driver pipeline and contains most option interpretation.

## Control flow

`link` initializes context and delegates to `linkerMain`. `linkerMain` handles lib-driver mode, parses options, sets time tracing and LLVM command-line options, configures threading, diagnostics, VFS/reproducer handling, search paths, machine type, default libraries, output mode, timestamp, optimization settings, LTO settings, manifest settings, PE header flags, debug/PDB settings, and warning/security options. It then queues explicit inputs, default libraries, whole archives, and directive-driven inputs, runs the task queue to read files, converts resources, creates import/export-related synthetic state, resolves aliases and undefineds, optionally creates import libraries, and moves into later linker phases such as call-graph handling and ICF setup.

File loading is asynchronous when configured: `enqueuePath` starts a future and enqueues a task that consumes the buffer, retries search paths if needed, handles repro records, and calls `addBuffer`. `addBuffer` dispatches by file magic to resources, archives, bitcode, COFF objects/import libraries, PDB files, unsupported objects, or executable errors. Archives lazily enqueue members through `enqueueArchiveMember`; thin archive members are loaded by path.

Directive parsing reads `.drectve` contents from input files, fast-paths exports/includes/excludes, applies default-library directives, no-default-library directives, fail-if-mismatch checks, manifest dependencies, edit-and-continue rejection, and export parsing. Search de-duplication uses filesystem unique IDs and visited library names to avoid adding the same input repeatedly.

## Dependencies

The implementation depends on almost every COFF subsystem: config, driver utilities, input files, LTO, mark-live, MinGW, PDB, symbol table, symbols, writer, LLVM option parsing, object/archive readers, VFS, Windows MSVC path detection, tar repro writer, time tracing, parallelism, and filesystem helpers. It also consumes APIs declared in `Driver.h`.

## Integration points

- `Config.h` is populated here and later read by all COFF subsystems.
- `InputFiles`, `ArchiveFile`, `ObjFile`, `ImportFile`, `BitcodeFile`, and `PDBInputFile` are constructed from file buffers here.
- `SymbolTable` receives files, undefined roots, directives, synthetic symbols, exports, and ARM64EC helper requests.
- `DLL.cpp`-level import/export generation depends on exports, delay-load sets, import library names, and machine state prepared here.
- Resource and manifest conversion feed generated COFF buffers back into normal object loading.
- Reproducer support records paths and response-file contents through `TarWriter`.

## Risks

The driver is option-order and compatibility sensitive. Many flags interact: `/dll`, `/driver`, `/entry`, `/subsystem`, `/debug`, `/incremental`, `/opt:ref`, `/opt:icf`, `/guard`, `/wholearchive`, `/defaultlib`, `/nodefaultlib`, MinGW auto-export, ARM64EC/ARM64X options, and ThinLTO modes. File de-duplication relies on filesystem unique IDs and lowercased library names, which can vary across VFS and host platforms. Asynchronous loading requires buffer lifetimes to be transferred into context-owned storage. Directive parsing has a fast path to avoid allocation overhead, so behavior must stay equivalent to normal option parsing for supported directive options.

## Test/build signals

Driver tests should invoke `lld-link`-style commands and assert diagnostics, selected output paths, default library search behavior, duplicate input suppression, directive handling, machine inference, manifest/resource behavior, debug/PDB flags, import library creation, MinGW auto-export, whole-archive behavior, and repro output. Integration tests that link small COFF inputs are essential because most driver bugs appear only after options flow into symbol resolution and writer behavior.
