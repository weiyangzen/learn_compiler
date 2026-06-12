# Research: sources/llvm-project/lld/MachO/SymbolTable.cpp

## Purpose
This file implements Mach-O symbol resolution, duplicate and undefined diagnostics, lazy input extraction, synthetic symbol creation, boundary-symbol recovery, and the global `symtab`. It is the main policy engine for deciding what a symbol name means after all inputs, dylibs, archives, and linker-created symbols are considered.

## Important APIs/Data Structures
`SymbolTable::insert()` maintains `symMap` and `symVector`, allocating `SymbolUnion` storage for new names and preserving pointer identity for existing names. `addDefined()`, `addUndefined()`, `addCommon()`, `addDylib()`, `addLazyArchive()`, `addLazyObject()`, and `addSynthetic()` implement precedence among symbol kinds.

`DuplicateSymbolDiag` and `dupSymDiags` delay duplicate reporting until dead-stripping information can be considered. `UndefinedDiag` and `undefs` aggregate code and non-code references for each unresolved symbol. `transplantSymbolsAtOffset()` moves local symbols from coalesced weak definitions into the prevailing input section when weak ODR coalescing occurs.

## Control Flow
Each add method starts by inserting or finding a symbol slot. Defined symbols override undefined, common, dylib, and lazy states; weak definitions coalesce with existing weak definitions, while strong duplicate definitions are queued for diagnostics. Undefined additions fetch lazy archive/object members or update dylib reference strength. Dylib additions preserve existing stronger definitions but can replace weaker dylib definitions or dynamic-lookup placeholders.

Undefined diagnostics flow through `treatUndefinedSymbol()`, which first tries `recoverFromUndefinedSymbol()`. Recovery handles section/segment start/end symbols, dtrace probes, explicit `-U`, and `-undefined` modes. Unrecovered symbols are stored with reference locations and later printed by `reportPendingUndefinedSymbols()` with optional typo/extern-C suggestions.

## Dependencies
The file depends on `ConcatOutputSection`, `Config`, `InputFiles`, `InputSection`, `Symbols`, `SyntheticSections`, lld error handling and memory allocation, and LLVM demangling. It uses output-section and output-segment helpers to create boundary symbols for otherwise missing sections/segments.

## Integration Points
Input parsers call this file while reading object, bitcode, archive, and dylib symbols. Relocation scanning calls `treatUndefinedSymbol()` when a relocation references an unresolved symbol. `SyntheticSections.cpp` uses `addSynthetic()` and `addUndefined()` for Mach-O header symbols, dyld binders, Objective-C support, and generated metadata. `OutputSection.cpp` and `OutputSegment.cpp` later assign final values to boundary symbols created here.

## Risks
The in-place replacement model means existing `Symbol *` pointers stay valid, but callers must re-check dynamic type after any operation that may resolve a symbol. Weak coalescing and local-symbol transplantation are sensitive to symbol ordering in input sections. Bitcode/native replacement warnings encode subtle LTO behavior. Undefined recovery can create synthetic sections after input gathering, so parent/output-section state must be set consistently.

## Test/Build Signals
Tests should cover strong duplicate diagnostics, dead-stripped duplicate suppression, weak coalescing, common symbol precedence, dylib weak-definition override, lazy archive/object extraction, `-U`, `-undefined` modes, dynamic lookup, section/segment boundary symbols, typo suggestions, extern-C suggestions, and LTO bitcode replacement warnings. The most useful runtime signals are linker diagnostics and final symbol table/export contents.
