# Research: sources/llvm-project/lldb/source/Plugins/SymbolFile/DWARF/AppleDWARFIndex.cpp

## Purpose
Implements the Apple accelerator-table-backed DWARF index. It queries `.apple_names`, `.apple_namespaces`, `.apple_types`, and `.apple_objc` sections to find DIEs for globals, functions, types, namespaces, and Objective-C metadata.

## Important APIs/data structures
`AppleDWARFIndex::Create` builds and extracts LLVM `AppleAcceleratorTable` objects. Query APIs include `GetGlobalVariables`, `GetObjCMethods`, `GetCompleteObjCClass`, `GetTypes`, `GetNamespaces`, `GetFunctions`, and `Dump`. The helper `SearchFor` converts accelerator entries to `DIERef` callbacks and optionally filters by DWARF tag and qualified-name hash. Static helpers check class/struct tag equivalence, `DW_ATOM_qual_name_hash`, `DW_ATOM_die_tag`, and `DW_ATOM_type_flags`.

## Control flow
Creation wraps each section in an accelerator table, attempts extraction, resets invalid tables, asserts valid backing buffers for nonempty sections, and returns an index only if at least one table remains. Name-based lookups call `equal_range` and pass matches through `DIERefCallback`. Regex global lookup scans all `.apple_names` entries and applies `Mangled(...).NameMatches(regex)`. CU-scoped globals scan `.apple_names` entries whose DIE offsets fall in the non-skeleton unit range.

Type lookup by `DWARFDeclContext` chooses the most selective path available: name+tag+qualified hash when both atoms exist, name-only fallback when tags are absent, or name+tag when only tags are present. Scoped type lookup can first probe the parent type name to avoid unnecessary DIE extraction. Objective-C complete class lookup prefers implementation-flagged entries and falls back to declarations unless implementation is required. Function lookup resolves matching `.apple_names` entries to DIEs through `SymbolFileDWARF` and delegates final filtering to `ProcessFunctionDIE`.

## Dependencies
The file depends on `AppleDWARFIndex.h`, `DWARFDeclContext`, `DWARFUnit`, DWARF logging, LLDB module/function abstractions, LLVM Apple accelerator tables, DWARF form values, and `llvm::djbHash`.

## Integration points
This index is used by `SymbolFileDWARF` to accelerate common symbol and type queries. It bridges LLVM accelerator entries to LLDB `DWARFDIE` callbacks through `DIERef` and `DIERefCallback`.

## Risks
Malformed accelerator tables are silently disabled after consumed extraction errors. Some fallback behavior is historical, such as searching `m_apple_names_up` in the no-tag type path, which requires that table to exist. Entries are assumed to carry DIE offsets where dereferenced; missing offsets would be risky in unchecked `*entry.getDIESectionOffset()` use. Apple tables may produce false positives, so downstream DIE validation remains important.

## Test/build signals
Tests should cover valid and invalid Apple accelerator sections, basename and regex global lookup, CU-restricted lookup, Objective-C implementation/declaration selection, type lookup with and without tag/hash atoms, function lookup with invalid DIE references, and `Dump` output indicating present indexes.
