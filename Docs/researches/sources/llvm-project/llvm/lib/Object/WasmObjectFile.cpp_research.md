# Research: sources/llvm-project/llvm/lib/Object/WasmObjectFile.cpp

Source group: `group-006369-c404fb053aeb`
Grouped report: `Docs/researches/groups/group-006369-c404fb053aeb_research.md`

## `sources/llvm-project/llvm/lib/Object/WasmObjectFile.cpp`
- Purpose: full Wasm object/shared-module parser and `ObjectFile` implementation, including section parsing, symbol table construction, relocations, custom metadata, and object-model queries.
- Important symbols: low-level readers (`readULEB128`, `readInitExpr`, `readSection`), `WasmObjectFile` constructor, `parse*Section` family, symbol/section/relocation accessors, `WasmSectionOrderChecker`, and helpers like `isValid*Index`/`getDefinedFunction`.
- Dependencies/integration: ties into `ObjectFile`/`SymbolicFile`, Wasm binary constants, LEB decoding, and LLVM error machinery; custom sections drive object semantics (`linking`, `name`, `dylink`, `reloc.*`, `target_features`, `producers`).
- Risks: mixed error strategy: many parse issues return `Error`, but primitive readers use `report_fatal_error`; some functionality is explicitly unsupported or partial (`compact import` format, unmodeled non-function composite types, symbol alignment/common size methods); symbol meaning changes depending on `HasLinkingSection`/`HasDylinkSection`, so parsing order and section-order validation matter.
