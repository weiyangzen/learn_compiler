# Research: sources/llvm-project/llvm/lib/ObjCopy/wasm/WasmReader.cpp

Source group: `group-006366-30fd8b5bf9fc`
Grouped report: `Docs/researches/groups/group-006366-30fd8b5bf9fc_research.md`

## `sources/llvm-project/llvm/lib/ObjCopy/wasm/WasmReader.cpp`
- Purpose: reads a `WasmObjectFile` into the objcopy Wasm `Object`.
- Important symbols: `Reader::create()` copies the module header, relocatable flag, and each `WasmSection`; known sections get canonical names via `sectionTypeToString`.
- Dependencies/integration: depends on `object::WasmObjectFile` parser structures and feeds the generic Wasm mutation pipeline.
- Risks/study notes: section contents are kept opaque; preserving `HeaderSecSizeEncodingLen` is important for stable-size rewrites later.
