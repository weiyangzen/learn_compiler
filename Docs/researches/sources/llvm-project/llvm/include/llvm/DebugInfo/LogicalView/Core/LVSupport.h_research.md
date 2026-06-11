# Research: sources/llvm-project/llvm/include/llvm/DebugInfo/LogicalView/Core/LVSupport.h

Source group: `group-006187-d99184cdcf84`
Grouped report: `Docs/researches/groups/group-006187-d99184cdcf84_research.md`

## `sources/llvm-project/llvm/include/llvm/DebugInfo/LogicalView/Core/LVSupport.h`
Purpose: collects shared utility types, property-bit helpers, formatting helpers, lexical-name helpers, and a two-level map container. Important symbols: global `getStringPool()`, `LVProperties<T>` with a `uint32_t` fast path or `std::bitset`, the `PROPERTY`/`KIND` macro families that synthesize `get/set/reset` methods, `LVDoubleMap`, path helpers, lexical-name APIs (`getInnerComponent`, `getAllLexicalComponents`, `getScopedName`), and `getCodeViewOperationCode()` for restoring truncated CodeView opcodes. Dependencies/integration: this header underpins most LogicalView classes, especially `LVSymbol`/`LVType`, by standardizing bitfield behavior and shared naming/path logic. Risks/study notes: the 32-bit bitmask path relies on enum ordinals being < 32; `LVDoubleMap` only accepts pointer `ValueType`; several declared helpers are ABI functions implemented elsewhere, so behavior around path normalization and lexical splitting is not visible here.
