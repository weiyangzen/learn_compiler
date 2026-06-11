# Research: sources/llvm-project/llvm/include/llvm/BinaryFormat/WasmRelocs.def

Source group: `group-006167-d295c5456bf4`
Grouped report: `Docs/researches/groups/group-006167-d295c5456bf4_research.md`

## `sources/llvm-project/llvm/include/llvm/BinaryFormat/WasmRelocs.def`
- Purpose: canonical relocation code list for wasm, used to generate `WasmRelocType`.
- Key content: relocation IDs cover function/table/global/type/tag indexes and memory address forms in 32/64-bit, TLS, relative, and local-relative variants.
- Integration/risk/study: strict numeric stability matters for object compatibility; intended for repeated include with `WASM_RELOC(name, value)` defined.
