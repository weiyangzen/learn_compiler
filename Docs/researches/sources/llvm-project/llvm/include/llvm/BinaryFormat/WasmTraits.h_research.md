# Research: sources/llvm-project/llvm/include/llvm/BinaryFormat/WasmTraits.h

Source group: `group-006167-d295c5456bf4`
Grouped report: `Docs/researches/groups/group-006167-d295c5456bf4_research.md`

## `sources/llvm-project/llvm/include/llvm/BinaryFormat/WasmTraits.h`
- Purpose: `DenseMapInfo` specializations for wasm structural types so they can be used as keys in LLVM hash maps.
- Key symbols: traits for `WasmSignature`, `WasmGlobalType`, `WasmLimits`, and `WasmTableType`, with custom empty/tombstone sentinels and hash/equality logic.
- Integration/risk/study: relies on sentinel values being impossible in real objects; `WasmLimits` hash/equality intentionally ignore `Maximum`/`PageSize` unless the corresponding flags are set.
