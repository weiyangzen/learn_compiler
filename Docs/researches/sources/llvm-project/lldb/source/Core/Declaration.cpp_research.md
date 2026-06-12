# Research: sources/llvm-project/lldb/source/Core/Declaration.cpp

## Purpose
`Declaration.cpp` implements formatting, comparison, and equality helpers for `lldb_private::Declaration`, the compact representation of a source declaration location made of file, line, and column.

## Important APIs/Data Structures
- `Declaration::Dump` prints a diagnostic-style `, decl = file:line:column` suffix or line/column-only fallback.
- `Declaration::DumpStopContext` prints source location text suitable for stop-context output and returns whether anything was emitted.
- `Declaration::MemorySize` reports `sizeof(Declaration)`.
- `Declaration::Compare` orders declarations by file, line, then column.
- `Declaration::FileAndLineEqual` compares file and line while allowing full or basename-style file comparison.
- `operator==` requires equal column, line, and `FileSpec`.

## Control Flow
Formatting first checks whether a file is present. With a file, it prints either the full `FileSpec` or only the filename, then appends valid line and column values. Without a file, it emits line and optional column, or column alone for `Dump`; `DumpStopContext` emits nothing for column-only declarations. Comparison delegates file ordering to `FileSpec::Compare` before numeric line/column checks.

## Dependencies
The implementation depends on `lldb/Core/Declaration.h`, `lldb/Utility/Stream.h`, `FileSpec`, and the `LLDB_INVALID_COLUMN_NUMBER` sentinel.

## Integration Points
Declarations appear in symbol, variable, type, and disassembly annotation paths when LLDB needs to show where something was declared. `Disassembler.cpp` uses declaration file and line data when building structured variable annotations. Stop-context and diagnostic output depend on the formatting choices here.

## Risks
`DumpStopContext` intentionally omits column-only declarations, while `Dump` prints them; callers must choose the intended behavior. `Compare` uses full file comparison unconditionally, whereas `FileAndLineEqual` can use partial comparison, so equality and ordering semantics are not interchangeable. Invalid line and invalid column sentinels must remain consistent with producers.

## Test/Build Signals
Focused tests can cover full-path versus filename output, line-only and column-only cases, invalid-column suppression, stop-context return values, file/line equality with full and non-full comparison, and strict equality. Build risk is low unless `FileSpec`, `Stream`, or declaration sentinel APIs change.
