# Research: sources/llvm-project/lld/wasm/Driver.cpp

## Purpose
`Driver.cpp` is the WebAssembly `wasm-ld` entry point. It owns the per-link `Ctx`, parses command-line options generated from `Options.td`, loads input files and archives, establishes linker configuration, creates ABI synthetic symbols, runs symbol resolution and LTO, performs section splitting and liveness marking, resolves the indirect function table, and finally calls `writeResult()`.

## Important APIs/Data Structures
Key APIs are `lld::wasm::link`, `Ctx::reset`, `LinkerDriver::linkerMain`, `LinkerDriver::addFile`, `LinkerDriver::createFiles`, `readConfigs`, `setConfigs`, and `checkOptions`. `LinkerDriver` stores the collected `InputFile *` list plus `inWholeArchive` and `inLib` state for archive-like loading. `WrappedSymbol` captures `--wrap` rewrites. The global `ctx` holds `Config`, object/stub/shared/bitcode vectors, synthetic symbol vectors, PIC state, and `WasmSym` ABI symbol handles.

## Control Flow
`link()` initializes diagnostics, allocates `SymbolTable`, initializes LLVM targets, then delegates to `linkerMain()`. `linkerMain()` parses args, handles help/version/reproduce, forwards `-mllvm`, reads and validates config, creates input file objects, checks output writability, registers trace/export symbols, creates synthetic symbols, adds all files to `symtab`, handles `--undefined`, exports, entry, destructors, wrappers, bitcode libcalls, stub libraries, LTO, optional symbols, signature variants, symbol wrapping, weak undefined stubs, section splitting, lazy demotion, `markLive()`, indirect table resolution, and output writing.

## Dependencies
This file depends on `Config.h`, `InputChunks.h`, `InputElement.h`, `MarkLive.h`, `SymbolTable.h`, `Writer.h`, common lld diagnostic/memory/reproduce utilities, LLVM option parsing, archive/object support, target initialization, parallel utilities, paths, process helpers, and tar writer support.

## Integration Points
It integrates all listed wasm linker components: `InputFiles` for file creation and archive members, `SymbolTable` for resolution and extraction, `LTO` through `compileBitcodeFiles`, `MarkLive` for GC, `InputChunks` for mergeable splitting, and writer-side output through `writeResult()`. `Options.td` controls the option IDs consumed here.

## Risks
Ordering is the main risk. Synthetic symbols must exist before file parsing, LTO must run before optional symbol finalization and weak undefined handling, mergeable sections must split before GC, and remaining lazy symbols must be demoted before liveness. Option interactions are dense: PIC/shared/relocatable/memory/table combinations can silently alter defaults or trigger errors. Archive extraction and `--wrap` mutate symbol identities, so stale pointers would be dangerous.

## Test/Build Signals
Build coverage comes from compiling generated `Options.inc` and this driver against the wasm lld target. Behavioral signals should include wasm-ld tests for archives, `--whole-archive`, `--start-lib`, `--wrap`, entry handling, shared/PIC restrictions, ThinLTO index-only, stub libraries, `--why-extract`, map output, GC, and memory/table import-export option conflicts.
