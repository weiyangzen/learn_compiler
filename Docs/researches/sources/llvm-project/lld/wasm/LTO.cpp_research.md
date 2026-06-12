# Research: sources/llvm-project/lld/wasm/LTO.cpp

## Purpose
`LTO.cpp` bridges wasm lld symbol resolution with LLVM’s LTO API. It configures regular and ThinLTO code generation, feeds bitcode files and symbol resolutions into LLVM LTO, handles index-only and cache modes, and converts generated native wasm object buffers back into `InputFile` objects for the normal linker pipeline.

## Important APIs/Data Structures
The main class is `BitcodeCompiler`, with `add`, `compile`, and `setBitcodeLibFuncs`. Helpers include `createConfig`, `getThinLTOOutputFile`, `undefine`, and `thinLTOCreateEmptyIndexFiles`. Important state includes `ltoObj`, per-task output buffers, cached memory buffers, file names, optional index output stream, and `thinIndices`.

## Control Flow
Construction creates the ThinLTO backend based on index-only/index-file/import-file/cache options and builds `llvm::lto::LTO`. `add()` walks each bitcode symbol, builds `lto::SymbolResolution`, marks prevailing symbols, visibility to regular objects, and linker redefinitions, then hands ownership of the bitcode input to LTO. Prevailing bitcode placeholders are changed back to undefined so generated native objects can define them. `compile()` runs LTO, writes or creates indexes as requested, optionally exits early for index-only mode, prunes cache, wraps non-empty native object buffers with lld `InputFile`s, and saves temps or explicit LTO object outputs.

## Dependencies
This file depends on `Config`, `InputFiles`, `Symbols`, lld filesystem/string/target-option helpers, LLVM bitcode writer, IR diagnostics, LTO config/runtime, cache support, codegen support, memory buffers, path helpers, and raw streams.

## Integration Points
`SymbolTable::compileBitcodeFiles()` owns the `BitcodeCompiler`, gathers bitcode libfunc exclusions, calls `add()` for all bitcode inputs, and parses returned native objects. `Driver.cpp` sets all LTO/ThinLTO options and handles early return for index-only mode. `BitcodeFile` from `InputFiles.cpp` supplies LLVM `lto::InputFile` objects.

## Risks
Incorrect `SymbolResolution` flags can cause LTO to internalize, drop, inline, or export the wrong symbol. ThinLTO path replacement and archive-member naming need to be unique and reproducible. Shared memory requires forced backend features to preserve TLS lowering assumptions. Cache and index-only paths must still emit expected empty files for lazy bitcode members.

## Test/Build Signals
Signals include regular LTO links, ThinLTO partitioned links, index-only outputs, imports files, cache reuse/pruning, `--save-temps`, `--lto-obj-path`, wrapped-symbol LTO behavior, shared-memory LTO with atomics/bulk-memory, and archive bitcode extraction tests.
