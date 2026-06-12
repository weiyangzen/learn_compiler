# Research: sources/llvm-project/lldb/source/Commands/CommandObjectSource.cpp

## Purpose
This file implements LLDB's `source` command family. It can report debug line entries, list source text around functions, addresses, files, or the current source-manager context, and dump or clear debugger/process source caches.

## Important APIs/data structures
- `CommandObjectSourceInfo` implements `source info` for line-entry metadata.
- `CommandObjectSourceList` implements `source list` for source text display.
- `CommandObjectSourceCache` groups `dump` and `clear` cache commands.
- `SourceManager` displays source lines and owns source-file caches.
- `ModuleList`, `Module`, `CompileUnit`, `Function`, `Symbol`, `SymbolContext`, `SymbolContextList`, `LineEntry`, and `Address` provide debug-info lookup.
- `FileLineResolver` finds breakpoint locations for source listings when requested.
- `OptionValueFileColonLine` parses file:line input for `source list`.

## Control flow
`source info` parses filters for line range, file, symbol, address, count, and module. It builds an optional module list, then chooses one of four paths: function lookup, address lookup, file lookup, or current-frame lookup. Function lookup finds functions and, if needed, function symbols, walks address ranges by target address byte size, resolves line contexts, and dumps unique line entries. Address lookup handles unloaded targets by file address and loaded targets by load address. File lookup walks compile units in selected modules.

`source list` supports repeat behavior, including reverse listing. It can list by function, address, last source-manager context, explicit line in last file, or file name. It resolves matching symbols/functions, de-duplicates source locations, backs up a few lines before function starts, optionally annotates breakpoint locations, handles loaded versus unloaded address lookup, detects ambiguous source file matches, and delegates final text rendering to `SourceManager::DisplaySourceLinesWithLineNumbers` or related helpers.

`source cache dump` prints debugger and optional process source file caches. `source cache clear` clears both debugger and process caches when present. The multiword constructor registers `info`, `list`, and `cache`.

## Dependencies
The file depends on debugger/source-manager APIs, file-line resolution, module and symbol debug-info APIs, target/process/stack-frame state, option parsing, generated source option tables, file specs, and standard optional support.

## Integration points
This implementation is the CLI layer over LLDB's debug-info lookup and source rendering systems. It integrates with target images, loaded section state, inline strategy, breakpoint-location search, source cache ownership at both debugger and process scope, and source-manager paging state.

## Risks
Source lookup behavior differs before and after target sections are loaded, so address handling must distinguish file and load addresses. Function source listing mutates `m_options.num_lines` while calculating display ranges. File matching can be ambiguous across compile units, and headers with inlined code require using the line-entry file rather than the compile unit primary support file. Breakpoint annotations depend on `FileLineResolver` state being cleared or reset at the right time. Some comparisons in `SourceInfo::operator<` use raw C-string pointer ordering, which is only suitable for set de-duplication if stable string storage assumptions hold.

## Test/build signals
Tests should cover `source info` by current frame, file, symbol, address, line ranges, counts, and module filters; unloaded and loaded address resolution; missing debug info diagnostics; `source list` by function, symbol fallback, address, explicit file, file:line, reverse repeat, current source-manager context, breakpoint annotations, ambiguous file matches, inline/header behavior; and source cache dump/clear with and without a process.
