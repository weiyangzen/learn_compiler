# Research: sources/llvm-project/lldb/source/Core/FileLineResolver.cpp

## Purpose
`FileLineResolver.cpp` implements a `Searcher` that resolves source-file and line requests into symbol contexts. In this subset, it primarily supports collecting all line-table entries for a file when the requested line number is zero; the specific-line branch is present but empty in this source.

## Important APIs/Data Structures
- `FileLineResolver` stores a `FileSpec`, requested line number, inline-search flag, and result `SymbolContextList` (`m_sc_list`).
- `SearchCallback` receives a `SearchFilter`, current `SymbolContext`, and optional `Address`, then inspects the compile unit and its support files/line table.
- `GetDepth` returns `eSearchDepthCompUnit`, so searches are scoped at compile-unit granularity.
- `GetDescription`, `Clear`, and `Reset` provide debugger-facing description and state lifecycle helpers.

## Control Flow
Construction captures the target file, line number, and whether inline matches should be considered. During search, `SearchCallback` takes `context.comp_unit` as the active compile unit. It proceeds when inline checking is enabled or when the requested file matches the compile unit primary file, using directory-sensitive comparison when the request includes a directory.

The callback then searches the compile unit support-file list for matching file indices. If a matching file index and line table exist, line number zero means "match all lines in this file." In that mode, it repeatedly calls `LineTable::FindLineEntriesForFileIndex` with append enabled, then searches for additional matching file indices because a compile unit may contain multiple support-file entries for the same path. For nonzero line numbers, the file currently reaches a comment placeholder and adds no results.

## Dependencies
The implementation depends on LLDB symbol and utility classes: `CompileUnit`, `LineTable`, `FileSpecList`, `FileSpec`, `ConstString`, `Stream`, `SearchFilter`, and `SymbolContext`. It uses the `Searcher` callback contract and returns LLDB search-depth values.

## Integration Points
This resolver is meant to be driven by LLDB search infrastructure, likely by breakpoint or source lookup flows that scan compile units through a `SearchFilter`. Results accumulate in `m_sc_list`, which downstream callers can inspect after the search. It integrates with compile-unit support-file indexing and line-table lookup rather than parsing source paths independently.

## Risks
- `SearchCallback` dereferences `context.comp_unit` without a null check, so callers must only invoke it for compile-unit contexts.
- The nonzero line-number branch is empty here, which means requests for a specific line will not add results from this implementation.
- File matching behavior changes when `m_inlines` is true: it bypasses the primary-file comparison and can search support files more broadly.
- Duplicate support-file entries are intentionally walked; consumers must tolerate multiple symbol contexts for one path.

## Test/Build Signals
Build signals are basic LLDB Core/Symbol compilation. Behavioral tests should cover file-only line-table collection (`line_no == 0`), duplicate support-file entries, primary-file directory-sensitive comparisons, inline-search behavior, and the currently empty specific-line path. A strong negative signal would be breakpoints or source lookups by exact file and nonzero line unexpectedly relying on this resolver and returning no locations.
