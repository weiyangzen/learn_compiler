# Research: sources/llvm-project/llvm/lib/MC/WasmObjectWriter.cpp

Source group: `group-006363-f96f76374966`
Grouped report: `Docs/researches/groups/group-006363-f96f76374966_research.md`

## `sources/llvm-project/llvm/lib/MC/WasmObjectWriter.cpp`
This is the full WebAssembly object writer, covering section framing, import/export/type tables, code/data/custom sections, relocation recording/application, linking metadata, COMDATs, split-DWARF output, and symbol-index spaces.

Key symbols/configuration: `SectionBookkeeping` tracks patchable wasm section sizes; `WasmRelocationEntry` records relocation type/addend/target section; `prepareImports` always imports `env.__linear_memory`, assigns indices for undefined funcs/globals/tables/tags, and synthesizes GOT globals; `recordRelocation` enforces wasm-specific constraints on subtraction expressions, `.init_array`, table-index relocs, and metadata-only section/function-offset relocs; `writeOneObject` is the main pipeline that builds `Functions`, `DataSegments`, `CustomSections`, `SymbolInfos`, `InitFuncs`, `Comdats`, then emits standard/custom/reloc sections.

Integration role is broad: it bridges LLVM MC fragments/fixups into the wasm tool-conventions object model, including `linking`, `reloc.*`, `producers`, and `target_features` custom sections. Risks/study notes: many hard failures guard unsupported states (`.fini_array`, unnamed temporary relocation targets, weak undefined globals/tags/tables, multi-function function sections, unsupported alias kinds); provisional relocation values are for readability only, not linker truth; and split-DWARF mode writes two wasm objects by filtering `.dwo` sections.
