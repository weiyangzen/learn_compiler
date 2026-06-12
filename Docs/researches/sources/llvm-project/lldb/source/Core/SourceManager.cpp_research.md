# Research: sources/llvm-project/lldb/source/Core/SourceManager.cpp

## Purpose

`SourceManager.cpp` manages source-file loading, caching, line indexing, source display, highlighting, stop-line/stop-column markers, checksum warnings, regex line search, and debugger/process source-file caches. It is the core path behind LLDB source listing commands and stop-context source display.

## Important APIs and Data Structures

- `SourceManager` tracks the last support file, last displayed line/count, default-file state, weak target/debugger links, and high-level display/search APIs.
- `SourceManager::File` owns a `SupportFile`, modification time, checksum, loaded `DataBuffer`, line-offset table, debugger/target weak links, and source-map modification id.
- `SourceFileCache` maps `FileSpec` to `FileSP` under reader/writer locking and can add resolved aliases, remove all aliases for a file, find, and dump cache contents.
- Display APIs include `DisplaySourceLinesWithLineNumbers*()`, `DisplayMoreWithLineNumbers()`, `SetDefaultFileAndLine()`, and `GetDefaultFileAndLine()`.
- File APIs include `CommonInitializer*()`, `SetSupportFile()`, `LineIsValid()`, `GetLineOffset()`, `DisplaySourceLines()`, `FindLinesMatchingRegex()`, and `CalculateLineOffsets()`.

## Control Flow

`GetFile()` first checks whether source caching is enabled. With caching, it tries the process cache, rejects stale path remaps, then tries the debugger cache, invalidates stale remaps, changed modification times, or missing files, and creates/caches a new `File` on miss. `File::CommonInitializer()` loads asynchronously and emits a progress event if loading takes longer than 500 ms.

File initialization materializes the `SupportFile`, records source-map state, tries target compile-unit lookup for basename-only paths, applies target and module source remapping when the original path is missing, reads bytes through `FileSystem`, and computes an on-disk checksum. Display paths compute line ranges, update the "last file" cursor, print breakpoint-count prefixes and current-line markers, call `File::DisplaySourceLines()` for highlighted text, optionally print a caret under the stop column, and warn once on checksum mismatch.

Line indexing currently forces full-file indexing: offsets start with a sentinel at index 0, then newline boundaries are recorded with CRLF handling and a final EOF offset. Regex search reads each line in range and applies `RegularExpression`.

## Dependencies

This file depends on `Debugger`, `Target`, `Process`, `ModuleList`, `CompileUnit`, `Function`, `LineEntry`, `SymbolContextList`, `PathMappingList`, `HighlighterManager`, `FileSystem`, `SupportFile`, `DataBuffer`, `RegularExpression`, `Stream`, `Progress`, and LLVM futures/time/formatting utilities.

## Integration Points

The command interpreter and stop-display paths use `SourceManager` for source listings. Target source-map settings, module source remapping, embedded/materialized support files, debugger and process caches, highlighter plugins, and checksum data from line tables all converge here.

## Risks

Cache invalidation depends on source-map modification ids and filesystem timestamps; stale data can survive if either signal is incomplete. `CalculateLineOffsets()` has partial-indexing branches asserted as unimplemented and always indexes the full file. Display code mixes LLDB's one-based debug line/column conventions with zero-based highlight columns. Asynchronous file loading captures shared inputs and still waits synchronously, so it helps progress reporting rather than latency. Checksum warnings rely on a once flag to avoid noisy repeated reports.

## Test/Build Signals

Build signals include Core, command, target, and highlighter code compiling. Runtime signals include `source list`, reverse/forward "more" listing, stop-context display with ANSI and caret column modes, breakpoint-location prefixes, source-map remapping, cache hit/miss and stale invalidation, checksum mismatch warnings, regex line search, and behavior for missing or embedded source files.
