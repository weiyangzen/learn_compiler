# Research: sources/llvm-project/llvm/lib/Object/ModuleSymbolTable.cpp

Source group: `group-006368-358036b78c57`
Grouped report: `Docs/researches/groups/group-006368-358036b78c57_research.md`

## `sources/llvm-project/llvm/lib/Object/ModuleSymbolTable.cpp`

Purpose: builds a symbol table from in-memory LLVM IR modules, including both `GlobalValue` symbols and symbols discovered from module-level inline assembly.

Important symbols/configuration:
- `ModuleSymbolTable::addModule` appends all `global_values()` and collected asm symbols; it asserts all added modules share the same target triple.
- `initializeRecordStreamer` is the key inline-asm parser setup:
  - skips parsing if prior diagnostics already failed
  - constructs target-specific MC parser stack (`MCRegisterInfo`, `MCAsmInfo`, `MCSubtargetInfo`, `MCInstrInfo`, `MCContext`, `MCAsmParser`, `MCTargetAsmParser`)
  - uses `RecordStreamer` in symbol-scanning mode
  - reports parser diagnostics back into LLVM IR diagnostics
  - assumes module-level asm uses AT&T syntax
- `CollectAsmSymbols` flushes symver directives and maps `RecordStreamer::State` to `BasicSymbolRef::Flags`. It also injects ELF/x86 `_GLOBAL_OFFSET_TABLE_` when relevant.
- `CollectAsmSymvers` extracts `.symver` aliases from the streamer.
- `printSymbolName` mangles `GlobalValue` names with `Mang`, with `__imp_` prefix for DLL-import globals; asm symbols are emitted verbatim.
- `getSymbolFlags` maps `GlobalValue` linkage/visibility/kind to `BasicSymbolRef` flags, including executable/indirect/common/weak/hidden/format-specific cases.

Dependencies/integration:
- Depends on LLVM IR (`Module`, `GlobalValue`, `Function`, `GlobalAlias`, etc.), MC parsing infrastructure, `RecordStreamer`, and target registry.
- Used where LLVM needs symbol-table-like access to IR modules, notably LTO-style flows or summary/index analysis.

Risks:
- Inline assembly parsing is target-dependent and best-effort; many early returns silently skip asm symbol extraction when target MC components are unavailable.
- Asm symbols are currently conservatively marked executable per comment, which may over-approximate semantics.
- The implementation allocates asm-only symbol records in an arena (`AsmSymbols`) and mixes them with `GlobalValue*` entries, so consumers must respect the tagged access pattern.

Study notes:
- The important conceptual split is IR-native symbols vs. parsed inline-asm symbols.
- `RecordStreamer` is the central abstraction to understand if following how asm declarations/definitions become symbol-table entries.
