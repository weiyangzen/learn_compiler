# Research: sources/llvm-project/lldb/include/lldb/Core/FileLineResolver.h

## Purpose
`FileLineResolver.h` defines a `Searcher` implementation that resolves a source file and line to matching symbol contexts. It can optionally include inlined instances of the requested file/line.

## Important APIs/Data Structures
`FileLineResolver` stores the target `FileSpec`, requested line number, accumulated `SymbolContextList`, and an `m_inlines` flag. Public APIs include constructors, `SearchCallback`, `GetDepth`, `GetDescription`, `GetFileLineMatches`, `Clear`, and `Reset`.

## Control Flow
The resolver is configured with a file, line, and inline-search choice. A `SearchFilter` drives traversal and calls `SearchCallback` with candidate `SymbolContext` values and optional addresses. Matches are appended to `m_sc_list`. `GetDepth` tells the search infrastructure how deep it must inspect symbol information.

## Dependencies
This header depends on `SearchFilter`, `Searcher`, `SymbolContext`, `SymbolContextList`, `FileSpec`, `Address`, `Stream`, and LLDB search-depth constants.

## Integration Points
It integrates with breakpoint resolution, source lookup, and module/target search flows that operate through `SearchFilter`.

## Risks
The default line number is `UINT32_MAX`, while a zero line has a special meaning in some source queries; callers should use `Reset` rather than mutating fields. Inline search can be expensive because it may require deeper line-table parsing.

## Test/Build Signals
Tests should cover file-only, file-line, inline-enabled, inline-disabled, clear/reset behavior, and description output. Build failures would generally indicate changes in `Searcher` virtual APIs.
