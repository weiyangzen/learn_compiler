# Research: sources/llvm-project/llvm/include/llvm/ObjCopy/wasm/WasmObjcopy.h

Source group: `group-006223-605db496d27b`
Grouped report: `Docs/researches/groups/group-006223-605db496d27b_research.md`

## `sources/llvm-project/llvm/include/llvm/ObjCopy/wasm/WasmObjcopy.h`
Purpose: declares WebAssembly objcopy backend entry point. Important symbols: `wasm::executeObjcopyOnBinary(const CommonConfig&, const WasmConfig&, object::WasmObjectFile&, raw_ostream&)`. Dependencies: `Compiler.h` and forward declarations. Integration role: dispatch target for Wasm binaries from generic objcopy. Risks/study notes: backend contract is narrow; all option validation sits above or below this declaration.
