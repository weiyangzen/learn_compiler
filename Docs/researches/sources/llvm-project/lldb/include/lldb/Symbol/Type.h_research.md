# Research: sources/llvm-project/lldb/include/lldb/Symbol/Type.h

## Purpose
`Type.h` declares LLDB's debug type model, type lookup query/result helpers, public API backing wrappers, and small containers for members, enum values, and type-or-name values.

## Important APIs and Data Structures
`LanguageSet` stores matching language bits. `CompilerContext` describes named compiler contexts used in type lookup. `TypeQueryOptions` controls exact matching, module search, module ignoring, namespace strictness, find-one behavior, and mangled-name search. `TypeQuery` parses or stores a fully/partially qualified type context and checks whether candidate compiler contexts and languages match. `TypeResults` stores unique matches in a `TypeMap` and tracks searched `SymbolFile *` instances.

`SymbolFileType` lazily resolves a type by symbol-file UID. `Type` stores type identity, symbol-file owner, context scope, encoding type/UID, optional byte size, declaration, `CompilerType`, resolve state, and language-specific payload. It supports byte size, children, aggregate/template checks, typedef and compiler-type resolution at forward/layout/full levels, memory read/write, format/encoding, scope parsing, and encoding-mask queries.

Public API backend classes include `TypeImpl`, `TypeListImpl`, `TypeMemberImpl`, `TypeAndOrName`, `TypeMemberFunctionImpl`, `TypeEnumMemberImpl`, and `TypeEnumMemberListImpl`.

## Control Flow
Type lookup builds a `TypeQuery`, uses basename/context/language/options to search symbol files efficiently, inserts unique matches into `TypeResults`, and stops early for find-one queries. Concrete `Type` objects are created by `SymbolFileCommon::MakeType`, stored by the owning symbol file, and resolve their `CompilerType` lazily to forward, layout, or full completeness. API wrapper classes hold module weak pointers and compiler types so SB API objects can validate module lifetime before use.

## Dependencies
The header depends on declarations, compiler declarations/types, type lists/maps/systems, `ConstString`, `UserID`, LLDB private declarations, LLVM integer and dense-set utilities, raw streams, optional values, and sets.

## Integration Points
This header is central to `SymbolFile`, `TypeSystem`, `CompilerType`, SB type APIs, expression evaluation, variable display, formatter lookup, and debug-info type completion. `TypeQuery` is the common contract between high-level type searches and symbol-file indexes.

## Risks
Types store raw `SymbolFile *` and `SymbolContextScope *`, so lifetime and module validation are critical. Type resolution state must be monotonic and accurate, or callers may use incomplete layouts. `ParsedName` stores `StringRef`s into the original name and cannot outlive it. Type lookup options can produce broad or narrow results depending on exact/module/namespace flags. Public API wrappers must reject stale modules to avoid accessing torn-down type systems.

## Test/Build Signals
Tests should cover type-name parsing, query context matching, language filtering, find-one stopping, searched-symbol-file deduplication, lazy UID resolution, typedef/encoding resolution, compiler-type resolve states, API wrapper module lifetime checks, enum/member/list wrappers, and memory read/write through types.
