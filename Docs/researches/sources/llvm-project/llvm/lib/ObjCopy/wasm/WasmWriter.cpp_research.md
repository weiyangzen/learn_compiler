# Research: sources/llvm-project/llvm/lib/ObjCopy/wasm/WasmWriter.cpp

Source group: `group-006366-30fd8b5bf9fc`
Grouped report: `Docs/researches/groups/group-006366-30fd8b5bf9fc_research.md`

## `sources/llvm-project/llvm/lib/ObjCopy/wasm/WasmWriter.cpp`
- Purpose: writes the Wasm objcopy model back to a module stream.
- Important symbols: `createSectionHeader` rebuilds section ID + ULEB size + optional custom-section name while preserving original size-encoding length when available; `finalize` precomputes total size and headers; `write` emits file magic/version and concatenated section headers plus raw contents.
- Dependencies/integration: uses Wasm constants, ULEB encoders, and `raw_ostream`.
- Risks/study notes: output stability depends on preserving `HeaderSecSizeEncodingLen`; section contents are written verbatim, so higher-level consistency is not revalidated.
