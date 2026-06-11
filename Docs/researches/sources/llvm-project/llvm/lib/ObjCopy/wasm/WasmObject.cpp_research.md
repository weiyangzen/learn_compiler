# Research: sources/llvm-project/llvm/lib/ObjCopy/wasm/WasmObject.cpp

Source group: `group-006366-30fd8b5bf9fc`
Grouped report: `Docs/researches/groups/group-006366-30fd8b5bf9fc_research.md`

## `sources/llvm-project/llvm/lib/ObjCopy/wasm/WasmObject.cpp`
- Purpose: implements mutable Wasm object helpers.
- Important symbols: `addSectionWithOwnedContents` preserves backing storage for newly added sections; `removeSections` either erases sections or tombstones them as empty custom sections for relocatable objects.
- Dependencies/integration: supports `WasmObjcopy.cpp` transformations and preserves `StringRef`/`ArrayRef` lifetime through `OwnedContents`.
- Risks/study notes: relocatable-object removal is intentionally lossy but conservative; renamed `.objcopy.removed` sections may still affect downstream tooling expectations.
