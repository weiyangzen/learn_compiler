# Research: sources/llvm-project/llvm/lib/ObjCopy/wasm/WasmObjcopy.cpp

Source group: `group-006366-30fd8b5bf9fc`
Grouped report: `Docs/researches/groups/group-006366-30fd8b5bf9fc_research.md`

## `sources/llvm-project/llvm/lib/ObjCopy/wasm/WasmObjcopy.cpp`
- Purpose: implements Wasm objcopy argument handling for section dump/remove/add and dispatches read/write.
- Important symbols: `isDebugSection`, `isEngineInterpretedSection`, `dumpSectionToFile`, `removeSections`, `handleArgs`, and `executeObjcopyOnBinary`.
- Dependencies/integration: uses generic `CommonConfig`, Wasm-specific `Object`, `Reader`, and `Writer`; section-selection logic maps common objcopy flags into Wasm behavior.
- Risks/study notes: only a narrow subset of objcopy features is supported; section policies differ for relocatable objects because true removal may invalidate symbol/relocation references.
