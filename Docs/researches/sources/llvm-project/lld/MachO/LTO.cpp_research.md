# Research: sources/llvm-project/lld/MachO/LTO.cpp

## Purpose
`LTO.cpp` implements Mach-O LLVM bitcode compilation for lld. It configures the LLVM LTO engine, feeds resolved bitcode symbols into it, runs full or ThinLTO backends, handles ThinLTO index-only modes and cache output, writes optional temporary/object outputs, and converts generated native object buffers back into Mach-O `ObjFile` instances.

## Important APIs/Data Structures
The central class is `BitcodeCompiler`. It owns an `llvm::lto::LTO` instance, per-task output buffers, optional cached memory buffers, optional index file output, the set of ThinLTO indices still needing empty files, and a `hasFiles` flag. Important helpers are `getThinLTOOutputFile`, `createConfig`, `saveOrHardlinkBuffer`, `thinLTOCreateEmptyIndexFiles`, `BitcodeCompiler::add`, and `BitcodeCompiler::compile`.

## Control Flow
Construction opens the ThinLTO index file when requested, chooses either a write-index backend or an in-process ThinLTO backend, and creates `lto::LTO` with Mach-O configuration. `add` builds one `lto::SymbolResolution` per bitcode symbol, marks prevailing definitions, computes export-dynamic and final-definition flags, records regular-object visibility, temporarily replaces prevailing lld symbols with undefined placeholders to avoid duplicate native-object definitions, then adds the file to LLVM LTO.

`compile` sizes task buffers, configures an optional ThinLTO file cache, invokes `ltoObj->run` if files were added, emits empty index/import files for remaining ThinLTO modules, supports index-only early return, prunes caches, saves temporary outputs, writes or hardlinks object buffers when `-object_path_lto` is set, and creates `ObjFile` objects marked `builtFromBitcode`.

## Dependencies
This file depends on Mach-O `Config`, `Driver`, `InputFiles`, `Symbols`, and `Target`; lld common filesystem/string/target-option helpers; LLVM LTO configuration, caching, bitcode writing, filesystem, path, and raw stream APIs. It reads many config fields including CPU/features, pass plugins, new pass-manager pipeline, time trace, PGO/CSIR, save temps, emit LLVM, ThinLTO job counts, cache policy, and object suffix replacement.

## Integration Points
`BitcodeFile` instances from `InputFiles.cpp` feed `BitcodeCompiler::add`. Generated `ObjFile` instances re-enter the ordinary Mach-O object parsing and layout pipeline. Symbol replacement coordinates with the global symbol table so LTO-generated native definitions can be loaded cleanly. ThinLTO index and imports outputs integrate with distributed build workflows, while `ltoObjPath`/save-temps support debugger and toolchain artifacts.

## Risks
Incorrect symbol resolution flags can change internalization, exports, interposition, and duplicate-symbol behavior. ThinLTO path handling must keep module names unique and respect suffix replacement. Cache hardlinking is optimized but must avoid races with pruning and dsymutil, hence copying buffer contents into new `ObjFile` memory references. Index-only mode returns no objects by design; callers must expect that. Object path validation differs for full LTO versus ThinLTO multi-task output.

## Test/Build Signals
Relevant tests include full LTO, ThinLTO, index-only, cache reuse/pruning, save-temps, emit-LLVM, pass plugin/mllvm forwarding, export-dynamic interactions, weak/common/private-extern bitcode symbols, and object-path errors. No build or tests were run for this research report.
