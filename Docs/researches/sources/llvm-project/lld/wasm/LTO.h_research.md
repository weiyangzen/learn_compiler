# Research: sources/llvm-project/lld/wasm/LTO.h

## Purpose
`LTO.h` declares the wasm linker’s bitcode compilation facade. It hides LLVM LTO setup behind `BitcodeCompiler`, letting the symbol table compile collected LLVM bitcode inputs into native wasm object files before the normal object-file pipeline continues.

## Important APIs/Data Structures
`BitcodeCompiler` exposes a constructor/destructor, `add(BitcodeFile &)`, `compile()`, and `setBitcodeLibFuncs(ArrayRef<StringRef>)`. It owns an `llvm::lto::LTO`, task output buffers, retained memory buffers, file names, an optional ThinLTO index output stream, and a dense set of ThinLTO index paths still needing placeholder files.

## Control Flow
The symbol table creates `BitcodeCompiler` once LTO is ready, adds every parsed `BitcodeFile`, and calls `compile()` to obtain generated `InputFile *` objects. Those objects are then parsed as regular wasm objects and appended to the object-file list.

## Dependencies
The header includes `Writer.h`, lld LLVM aliases, LLVM dense sets, small strings, raw streams, memory ownership utilities, and vector support. It forward-declares `llvm::lto::LTO`, `BitcodeFile`, and `InputFile`.

## Integration Points
`SymbolTable.h` includes this header and stores a `std::unique_ptr<BitcodeCompiler>`. `InputFiles.h` defines `BitcodeFile`, while `LTO.cpp` implements the facade. `Driver.cpp` sets the configuration fields consumed by the compiler.

## Risks
Because the header exposes only coarse operations, correctness depends on `add()` and `compile()` being called after all bitcode files are known and before native layout. Returned `InputFile *` objects are allocator-owned by lld’s arena style; callers must not assume ordinary ownership or lifetime semantics.

## Test/Build Signals
Build signals are include and linkage correctness between the symbol table and LTO implementation. Behavioral tests should cover no-bitcode links, single and multi-partition LTO, ThinLTO index-only, cache-backed ThinLTO, and repeated links ensuring `BitcodeFile::doneLTO` prevents late additions.
