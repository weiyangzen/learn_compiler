# Research: sources/llvm-project/clang/include/clang/Basic/IdentifierTable.h

Source group: `group-004791-99863f8b26e3`
Grouped report: `Docs/researches/groups/group-004791-99863f8b26e3_research.md`

## `sources/llvm-project/clang/include/clang/Basic/IdentifierTable.h`
- Purpose: declares Clang’s identifier intern table, per-identifier metadata (`IdentifierInfo`), Objective-C selector infrastructure, and related lookup/iteration abstractions.
- Important symbols: `TokenKey` bitmask flags model language/extension availability for keywords; `KeywordStatus` and `getKeywordStatus` classify them. `IdentifierInfo` packs token kind, builtin/ObjC/notable IDs, macro state, poisoning, AST deserialization flags, contextual keyword flags, and frontend token info into a tightly packed 64-bit-ish layout. `IdentifierTable` owns a `StringMap<IdentifierInfo*>` and optional external lookup. `Selector`, `MultiKeywordSelector`, and `SelectorTable` implement compact Objective-C selector uniquing.
- Dependencies: pulls in builtins, diagnostics, source locations, token kinds, LLVM `StringMap`, `FoldingSet`, pointer/tag utilities, allocators, and `Builtins.inc` / `TokenKinds.def` generated data. It is tightly coupled to `DeclarationName` storage conventions.
- Integration role: this is a core lexical/preprocessor/AST boundary type. Every identifier token points to `IdentifierInfo`; macro handling, keyword recognition, future-compat diagnostics, AST deserialization tracking, and Objective-C selector uniquing all depend on it.
- Risks: this file is dense with layout and encoding assumptions. Bitfield widths, `InterestingIdentifier` ordering, `IdentifierInfoAlignment`, and `Selector` pointer-tag encoding are all delicate. Comments explicitly warn that `Selector`/`DeclarationName` are tightly coupled; reordering union members or enum values can break opaque-pointer conversions. `RecomputeNeedsHandleIdentifier()` encodes a performance-critical approximation of preprocessor behavior and must stay aligned with `HandleIdentifier`.
- Study notes: useful subareas are: `IdentifierInfo` state machine for macros/keywords/poisoning, external lookup flow in `IdentifierTable::get`, reserved-identifier helpers, and Objective-C selector compaction. This header is foundational and performance-sensitive.
