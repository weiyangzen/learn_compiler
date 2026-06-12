# Research: sources/llvm-project/compiler-rt/lib/tsan/rtl/tsan_symbolize.h

## Purpose
This header declares TSan symbolization entry points used by report construction.

## Important APIs/data structures
It declares `EnterSymbolizer`, `ExitSymbolizer`, `SymbolizeCode`, `SymbolizeData`, `SymbolizeFlush`, and `NewReportStackEntry`. Return types are sanitizer `SymbolizedStack` and TSan `ReportLocation`/`ReportStack`.

## Control flow
Callers enter symbolization, request code or data symbolization, flush cached symbolizer state if needed, then exit symbolization. Stack report nodes can be created through the declared helper.

## Dependencies
It includes `tsan_defs.h` and `tsan_report.h`, tying symbolization to report data structures.

## Integration points
Included by `tsan_rtl_report.cpp` and the implementation file. It is part of the internal boundary between raw PC collection and printable reports.

## Risks
The header exposes raw pointers with allocator-owned lifetimes. Callers must avoid invoking symbolization in contexts where interceptor recursion is not ignored.

## Test/build signals
Compilation validates the report/symbolizer type boundary. Runtime report tests validate that symbolized stacks and globals appear in reports.
