# Research: sources/llvm-project/llvm/lib/ObjCopy/wasm/WasmReader.h

Source group: `group-006366-30fd8b5bf9fc`
Grouped report: `Docs/researches/groups/group-006366-30fd8b5bf9fc_research.md`

## `sources/llvm-project/llvm/lib/ObjCopy/wasm/WasmReader.h`
- Purpose: declares the Wasm reader.
- Important symbols: `Reader::create()` and stored `const object::WasmObjectFile &WasmObj`.
- Dependencies/integration: minimal adapter from parsed Wasm binary to mutable objcopy object.
- Risks/study notes: no staged sub-readers because the object model is intentionally simple.
