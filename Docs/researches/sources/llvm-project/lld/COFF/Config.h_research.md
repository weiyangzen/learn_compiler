# Research: sources/llvm-project/lld/COFF/Config.h

## Purpose

`Config.h` defines the global configuration model for the COFF linker. It centralizes parsed command-line state, output image policy, debug/PDB options, import/export options, LTO options, manifest options, security flags, search behavior, and diagnostic stream helpers. Most COFF subsystems read from `Configuration` through `COFFLinkerContext`.

## Important APIs and data structures

- Machine aliases `AMD64`, `ARM64`, `ARM64EC`, `ARM64X`, `ARMNT`, and `I386` provide short names for common COFF machine constants.
- `ExportSource` records where an export came from: directives, `/export`, module definition, auto-export, or unset.
- `EmitKind` distinguishes object, LLVM IR, and assembly save-temp output modes.
- `Export` represents one exported symbol, including internal name, external name, `EXPORTAS`, GNU import name, symbol pointer, ordinal, noname/data/private/constant flags, forwarder target, source, symbol name, and final DLL export name.
- `DebugType`, `GuardCFLevel`, `ICFLevel`, and `BuildIDHash` encode option families for debug emission, control-flow guard tables, identical COMDAT folding, and build ID generation.
- `Configuration` is the main state bag. It includes machine/output identity, subsystem and entry policy, garbage collection and ICF flags, debug/PDB settings, default library suppression, DLL/import-library state, delay-load settings, ARM64EC helper state, LTO and ThinLTO settings, section merge/order settings, manifest data, same-address pairs, fail-if-mismatch data, map file paths, VFS, image layout constants, PE header flags, MinGW behavior, warning controls, repro controls, and emit mode.
- `COFFSyncStream` wraps `SyncStream` with a `COFFLinkerContext` and underlies `Log`, `Msg`, `Warn`, `Err`, `Fatal`, and `errCount`.

## Control flow

`Configuration` is populated primarily by the driver after argument parsing. Later phases treat it as read-mostly global state: input processing consults machine and default-library settings, the resolver uses GC roots and force flags, the writer uses layout and PE header fields, DLL import/export builders use DLL and delay-load state, debug/PDB code uses debug flags and paths, and LTO code uses ThinLTO/cache/distributor options. Diagnostic helpers create context-aware streams so messages use the active linker context and error handler state.

## Dependencies

The file depends on LLD common error handling, LLVM containers, `llvm::object::COFF`, cache pruning, and virtual file system support. It forward-declares `COFFLinkerContext`, `DefinedAbsolute`, `StringChunk`, `Symbol`, `InputFile`, and `SectionChunk` to keep the configuration type available without pulling in full subsystem definitions.

## Integration points

- `Driver.cpp` parses command-line and directive options into `Configuration`.
- `Chunks.h` reads machine aliases and image settings for chunk behavior, architecture classification, and absolute pointer sizes.
- `DLL.cpp` reads `wordsize`, `is64`, `dllOrder`, `machine`, `outputFile`, and `imageBase` while constructing import/export tables.
- `DebugTypes.cpp` reads debug mode, global hash mode, summary reporting, and warning policy through the context.
- Symbol resolution, writer, LTO, resource conversion, manifest creation, and map generation all depend on fields in this struct.

## Risks

The struct is broad and mutable, so option interactions are easy to break if a field is set too late or interpreted differently by two subsystems. Many booleans default to link.exe-compatible behavior, and changing defaults can silently alter PE headers or generated metadata. `StringRef` fields often point into argument storage owned by the driver/context, so lifetime assumptions matter. Security flags such as CFG, SafeSEH, NX, dynamic base, CET compatibility, and high-entropy VA affect output correctness beyond simple linking. `is64()` depends on `machine`, so code that reads word size before machine selection can misbehave.

## Test/build signals

Validation should cover option parsing and resulting PE headers, import-library naming, debug/PDB path handling, default library suppression, `/guard`, `/safeseh`, `/opt`, `/manifest`, `/merge`, `/section`, ThinLTO flags, MinGW options, and machine-specific defaults. Since this is a header-only configuration contract, build errors catch many renames, but behavioral regressions require linker tests that run the driver and inspect emitted files or diagnostics.
