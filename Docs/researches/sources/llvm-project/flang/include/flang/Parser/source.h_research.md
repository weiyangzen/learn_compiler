# Research: sources/llvm-project/flang/include/flang/Parser/source.h

## Purpose

This header declares source-file loading and source-position services. It normalizes file content, records line starts, tracks alternate paths from line directives, and provides search helpers for source discovery.

## Important APIs/data structures

- `DirectoryName`, `LocateSourceFile`, and `LocateSourceFileAll` support include/source path lookup.
- `SourcePosition` carries a `SourceFile`, display path, logical line and column, and true physical line number.
- `SourceFile` owns a memory buffer, path, line-start offsets, byte-order-mark boundaries, encoding, distinct saved paths, and line-directive origins.
- `SourceFile::Open`, `ReadStandardInput`, `Close`, `content`, `bytes`, `lines`, `GetSourcePosition`, `GetLineStartOffset`, `SavePath`, `LineDirective`, and `Dump` are the central APIs.

## Control flow

A source file is opened or read from standard input, then private helpers read the file, identify the payload excluding BOM, and record line starts after normalizing line endings and ensuring final newline behavior. Source-position queries map byte offsets to line and column, applying `LineDirective` origin information when present.

## Dependencies

The header depends on parser character encoding definitions, `flang/Common/reference.h`, LLVM `MemoryBuffer`, LLVM `raw_ostream`, and standard containers.

## Integration points

- `AllSources` owns `SourceFile` instances and delegates file opening, stdin reads, and source-position queries.
- Provenance origin nodes refer to `SourceFile` content and positions.
- Preprocessor line directives call into `SourceFile::LineDirective`.
- Diagnostics use `SourcePosition` to display paths and line/column data.

## Risks

- Normalization affects byte offsets, so payload bounds and line starts must stay consistent.
- BOM and encoding recognition must align with the prescanner.
- `SourcePosition` contains references, so referenced source files and saved path strings must outlive position objects.
- Line directives can separate displayed path/line from physical path/line, which consumers must handle explicitly.

## Test/build signals

Tests should cover CRLF and final-newline normalization, BOM handling, standard input, search-path lookup, line directive remapping, saved alternate paths, and line/column lookup at file boundaries.
