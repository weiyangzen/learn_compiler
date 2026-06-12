# Research: sources/llvm-project/flang/lib/Parser/source.cpp

## Purpose

`source.cpp` implements source-file loading and source-position utilities for the parser. It opens files or standard input, normalizes line endings, ensures a final newline, detects UTF-8 BOMs, records line starts, resolves search paths, and maps byte offsets to user-facing file/line/column positions.

## Important APIs and Data Structures

- `SourceFile::Open()`, `ReadStandardInput()`, `ReadFile()`, and `Close()` manage file content buffers.
- `RecordLineStarts()` builds the line-start index used by source-position lookups.
- `IdentifyPayload()` detects UTF-8 byte order marks.
- `DirectoryName()`, `LocateSourceFile()`, and `LocateSourceFileAll()` support include/search-path resolution.
- `RemoveCarriageReturns()` normalizes CRLF/line-boundary CR while preserving in-line carriage returns.
- `GetSourcePosition()`, `SavePath()`, and `LineDirective()` manage logical source origins and line directives.

## Control Flow

Opening a file obtains an LLVM writable memory buffer, then `ReadFile()` removes carriage returns, appends a final newline if needed, detects BOM payload encoding, and records line starts. `GetSourcePosition()` binary-searches line starts, applies any recorded logical origin from line directives, and returns both logical and true line numbers.

## Dependencies

The file depends on `source.h`, common idioms, parser character buffers and encoding definitions, LLVM filesystem/path/memory buffer utilities, LLVM algorithms, and raw streams. It is used by provenance and prescan code that need stable source bytes and source-position mapping.

## Integration Points

`AllSources` opens `SourceFile` objects and assigns them provenance ranges. `Prescanner` reads source bytes through provenance-backed `AllSources` access and uses `DirectoryName()` when resolving Fortran `INCLUDE` paths relative to the current file. Diagnostics ultimately call `SourceFile::GetSourcePosition()`.

## Risks

Line ending normalization and final-newline insertion affect byte offsets, so line-start recording must happen after normalization. `GetSourcePosition()` assumes offsets are within the normalized buffer. Search-path behavior preserves current-directory formatting, which can affect diagnostics and dependency reporting. BOM handling currently identifies UTF-8 only.

## Test and Build Signals

Signals include source files with missing final newlines, CRLF and CR variants, stdin input, include search paths, line directives, UTF-8 BOM files, and diagnostics reporting correct logical and true lines.
