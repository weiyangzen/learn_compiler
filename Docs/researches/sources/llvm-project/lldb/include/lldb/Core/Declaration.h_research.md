# Research: sources/llvm-project/lldb/include/lldb/Core/Declaration.h

## Purpose
`Declaration.h` defines `lldb_private::Declaration`, a compact value object describing where a debug entity was declared in source code. It stores a file, line, and column and is used for functions, blocks, inline functions, types, variables, and other symbol/debug objects.

## Important APIs/Data Structures
The primary data fields are `FileSpec m_file`, `uint32_t m_line`, and `uint16_t m_column`. Constructors accept a `FileSpec` plus optional line and column or copy from a pointer. Key APIs include `Compare`, `FileAndLineEqual`, `Dump`, `DumpStopContext`, `MemorySize`, accessors/mutators, `IsValid`, and `operator bool`.

## Control Flow
Callers build or mutate a declaration as debug info is parsed. Validity requires a non-empty file and a line that is neither zero nor `LLDB_INVALID_LINE_NUMBER`. Dumping writes source-location text to a `Stream`; comparison first orders by file, then line, then column.

## Dependencies
The class depends on `FileSpec`, `Stream`, LLDB line/column constants, and `lldb-private.h`.

## Integration Points
Declaration objects are embedded in higher-level symbol entities and feed stop-context display, source lookup, diagnostics, and user-facing descriptions.

## Risks
`Clear` sets column to zero while default construction uses `LLDB_INVALID_COLUMN_NUMBER`, so code must use documented validity semantics rather than assuming a single invalid column value. File matching can be full or partial depending on `FileAndLineEqual`'s `full` argument.

## Test/Build Signals
Unit tests should cover default invalid state, pointer construction from null and non-null declarations, file/line equality with full and partial paths, ordering stability, and stream output with full-path toggles.
