# Research: sources/llvm-project/lld/MachO/Driver.h

## Purpose
Declares the Mach-O linker's command-line parser wrapper, option IDs, file-loading helpers, LC_LINKER_OPTION handling, path search utilities, dependency tracking, and dylib cache reset entry points.

## Important APIs and Data Structures
`MachOOptTable` derives from `llvm::opt::GenericOptTable` and exposes `parse()` and `printHelp()`. The `OPT_*` enum is generated from `Options.inc`. Public helpers include `parseLCLinkerOption()`, `resolveLCLinkerOptions()`, `createResponseFile()`, `resolveDylibPath()`, `loadDylib()`, `resetLoadedDylibs()`, `findPathCombination()`, `rerootPath()`, `getModTime()`, `printArchiveMemberLoad()`, and `removeSimulator()`. `DependencyTracker` records inputs, outputs, and not-found paths.

## Control Flow
The header describes services used by `Driver.cpp` and `DriverUtils.cpp`. Parsing produces an `InputArgList`; file and dylib helpers are called while inputs are collected; dependency tracking writes a compact opcode stream after output generation.

## Dependencies
Depends on LLD common LLVM aliases, LLVM option parsing, Mach-O constants, memory buffers, sets, and optional values. It forward-declares `DylibFile` and `InputFile` to keep the interface light.

## Integration Points
`Driver.cpp` owns the main `link()` pipeline and calls these helpers. `DriverUtils.cpp` implements most path, parser, dylib, and dependency operations. Input-file parsing and dylib re-export loading depend on `loadDylib()`.

## Risks
Generated `Options.inc` must exist before this header is compiled. `DependencyTracker` owns not-found strings because some paths are temporary. Dylib loading has recursive re-export behavior, so cache reset and pointer stability are important. Header APIs expose global-driver behavior and should remain narrow to avoid coupling.

## Test and Build Signals
Signals include option parsing tests, `--help`, response file expansion, dependency info output, dylib `.tbd` versus `.dylib` resolution, syslibroot rerooting, LC_LINKER_OPTION auto-link tests, and repeated-link cleanup tests.
