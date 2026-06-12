# Research: sources/llvm-project/lld/ELF/LTO.cpp

## Purpose
`LTO.cpp` implements the ELF linker's LLVM LTO integration. It translates linker options and symbol-table decisions into `llvm::lto::Config`, feeds bitcode files to LLVM LTO/ThinLTO/DTLTO, handles cache and index-file modes, saves temporary artifacts, and converts generated native buffers back into ELF object inputs.

## Important APIs/Data Structures
- `createConfig(Ctx &)` builds `lto::Config` with target options, code model, relocation model, optimization levels, basic block sections/address maps, remarks, profiles, pass plugins, debug and time-trace settings, save-temps hooks, and bitcode emission hooks.
- `createAddBufferFn` creates callbacks used by ThinLTO cache or DTLTO backends to store generated buffers and module names.
- `BitcodeCompiler::BitcodeCompiler` selects a ThinLTO backend: index writer, out-of-process distributed backend, or in-process backend; then constructs `lto::LTO` or `lto::DTLTO`.
- `BitcodeCompiler::add` computes `lto::SymbolResolution` records from lld symbols and bitcode symbols, including prevailing, visible-to-regular-object, dynamic export, final-definition, and linker-redefined flags.
- `BitcodeCompiler::compile` runs LTO, emits empty indexes where required, handles index-only exits, prunes caches, saves object paths, names generated LTO object files, and creates ELF object files from generated buffers.
- `thinLTOCreateEmptyIndexFiles` emits empty indexes for lazy archive bitcode files not extracted into the link.

## Control Flow
Construction configures LLVM code generation and backend execution. `add` is called for each bitcode input and temporarily demotes prevailing bitcode definitions to internal-file undefined placeholders after passing resolution to LLVM, preventing premature ELF symbol treatment. `compile` allocates task buffers, configures cache callbacks, runs `ltoObj->run`, handles ThinLTO index-only or emitted-index paths, optionally saves generated buffers, then loops over task outputs. Non-empty native object buffers are assigned deterministic `.lto...o` or `.s` names; object output is reintroduced through `createObjFile` unless assembly-only emission was requested.

## Dependencies
The implementation depends on `Config.h`, `InputFiles.h`, `SymbolTable.h`, `Symbols.h`, lld filesystem/string/target-option helpers, LLVM bitcode writer, DTLTO, LTO, caching, codegen, memory buffer, and path utilities.

## Integration Points
The symbol table controls LTO resolution and receives side effects such as `referencedAfterWrap`, exported status, and script-defined/wrapped symbol handling. `ctx.bitcodeFiles` and `ctx.lazyBitcodeFiles` drive compile and empty-index behavior. `createObjFile` connects generated native code to the normal ELF input pipeline. Save-temps, cache pruning, ThinLTO imports files, index files, and DTLTO distributor arguments integrate with command-line outputs and build systems.

## Risks
Incorrect resolution flags can over-internalize symbols, inhibit optimization, break dynamic exports, or mishandle wrapped/script-defined symbols. ThinLTO index-only mode intentionally stops before producing native objects. Buffer lifetime and task indexing must match LLVM's `getMaxTasks`. Generated object naming handles archive member identifiers specially; path handling errors could overwrite temps or reduce reproducibility. DTLTO and cache callbacks share `files`/`filenames` arrays, so task counts and callback ordering are important.

## Test/Build Signals
Useful signals include LTO/ThinLTO tests for exported symbols, `--wrap`, linker-script symbols, `--thinlto-index-only`, empty indexes for lazy archive members, DTLTO paths, ThinLTO cache pruning, save-temps/prelink output, `--emit-llvm`, `--lto-emit-asm`, basic block sections/address maps, optimization remarks, and pass plugin configuration.
