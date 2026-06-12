# Research: sources/llvm-project/clang-tools-extra/clangd/index/SymbolLocation.cpp

## Purpose
This file implements packed line/column setters and stream output for `SymbolLocation`.

## Important APIs/Data Structures
`Position::setLine()` and `setColumn()` clamp values to representable maxima and update the packed 32-bit field. `operator<<` prints either `(none)` or URI plus half-open range.

## Control Flow
Setters preserve the other packed component while updating one component. Printing checks the location's boolean conversion to detect empty file URI.

## Dependencies
It depends on `SymbolLocation.h` and LLVM raw streams through the header.

## Integration Points
Locations are used in symbols, refs, serialization, merge preferences, and user-facing xref/completion responses.

## Risks
Line/column overflow saturates silently, so very large generated files lose precise location data. The file URI pointer must be non-null and stable when printed or compared.

## Test/Build Signals
Tests should cover packing/unpacking, overflow saturation, preserving components across setters, empty-location formatting, and normal range formatting.
