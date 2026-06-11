# Research: sources/llvm-project/clang/include/clang/Basic/WebAssemblyReferenceTypes.def

Source group: `group-004794-86250128c0b8`
Grouped report: `Docs/researches/groups/group-004794-86250128c0b8_research.md`

## `sources/llvm-project/clang/include/clang/Basic/WebAssemblyReferenceTypes.def`
- Purpose: X-macro table for WebAssembly builtin reference types.
- Important symbols/configuration: currently defines one reference type, `__externref_t`, with mangling base `externref_t`, builtin id `WasmExternRef`, singleton `WasmExternRefTy`, and address space `10`.
- Dependencies/integration: includers define `WASM_REF_TYPE` or `WASM_TYPE` to generate builtin type declarations or tables; this feeds Clang’s builtin-type inventory for Wasm reference types.
- Risks/study notes: address space is encoded in the schema entry, so downstream code must keep builtin typing, mangling, and address-space rules aligned when adding more Wasm refs.
