# Research: sources/llvm-project/lld/MachO/InputFiles.h

## Purpose
`InputFiles.h` declares the Mach-O linker's input-file model. It defines the common `InputFile` base and concrete file kinds for object files, opaque `-sectcreate` payloads, dylibs/TBDs, archives, and LLVM bitcode. It also declares the section/subsection model that lets Mach-O sections be split into independently live, independently laid-out input sections.

## Important APIs/Data Structures
`InputFile` owns common state: `MemoryBufferRef mb`, `symbols`, `sections`, `objCImageInfo`, `archiveName`, deterministic `id`, and lazy/compatibility flags. `Section` records source segment/section names, flags, input address, and `Subsections`. `Subsection` maps an offset in the original section to an `InputSection`. `ObjFile` exposes parsing, debug, data-in-code, optimization-hint, call-graph, FDE, and alias state. `DylibFile` tracks install names, umbrella/exporting files, rpaths, allowable clients, versions, ordinals, reference state, synthetic dylibs, and hidden symbols. `ArchiveFile` tracks archive members already loaded eagerly or lazily. `BitcodeFile` wraps `llvm::lto::InputFile`.

## Control Flow
The header establishes a file-kind dispatch model through `InputFile::Kind` and `classof` helpers. Native objects and bitcode files can be created lazily and later extracted. `ObjFile::parse` and `parseLazy` are templated over LP64/ILP32 layouts, and section/symbol/relocation parsing helpers are private to preserve the construction order. `DylibFile` parsing exposes separate load-command, reexport, and explicit-link checks. Archive fetching converts archive children to object or bitcode files. The command-finding templates walk Mach-O load commands from a header pointer using the active target header size.

## Dependencies
This header depends on `MachOStructs.h`, `Target.h`, lld common DWARF/memory wrappers, LLVM ADT containers, Mach-O binary format declarations, LLVM archive objects, memory buffers, threading support, and TextAPI readers. It forward-declares LLVM LTO and TAPI types and local MachO classes to keep the interface reasonably narrow.

## Integration Points
Almost every Mach-O linker phase sees these declarations. The driver constructs `InputFile` subclasses; the symbol table consumes `symbols`; `InputSection` and output layout consume `sections` and `subsections`; LTO consumes `BitcodeFile`; map files and diagnostics use `toString`; live marking and writer phases use `ObjFile` unwind/FDE/debug metadata. `readFile`, `extract`, `cachedReads`, and `unprocessedLCLinkerOptions` are cross-file coordination points.

## Risks
The types expose substantial mutable state, so ordering assumptions matter. `Section` is deliberately non-movable because pointers are stored elsewhere. `findCommand` trusts a valid Mach-O header and target header size; callers must ensure buffers are compatible. `compatArch` and `lazy` flags affect whether symbols and sections exist, so consumers need to tolerate partially parsed files. The public vectors contain raw pointers allocated in lld arenas, making lifetime tied to linker context rather than object ownership.

## Test/Build Signals
Compile failures in many MachO sources would catch signature drift. Behavioral coverage should include object/lazy archive/bitcode/dylib paths, load-command scanning, and diagnostics that use file/section stringification. No build or tests were run for this research report.
