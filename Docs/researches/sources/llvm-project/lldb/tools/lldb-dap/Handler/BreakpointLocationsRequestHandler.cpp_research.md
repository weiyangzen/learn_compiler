# Research: sources/llvm-project/lldb/tools/lldb-dap/Handler/BreakpointLocationsRequestHandler.cpp

## Purpose
Implements DAP `breakpointLocations`, returning valid breakpoint positions in source or assembly ranges.

## Important APIs/data structures
Uses `BreakpointLocationsArguments`, `BreakpointLocationsResponseBody`, `SBCompileUnit`, `SBLineEntry`, `SBInstructionList`, and source references.

## Control flow
Normalizes requested line/column range. For assembly source references, it maps line numbers to instruction indices in a symbol. For source files, it scans compile-unit line tables, filters by file/line/column, sorts, deduplicates, and returns DAP locations.

## Dependencies
Depends on `DAP`, request handler definitions, LLDB compile-unit/symbol/instruction APIs, and LLVM sorting/unique utilities.

## Integration points
Uses DAP target lookup and source-reference values produced by disassembly/source-reference code.

## Risks
Source matching compares LLDB string-pool filename/directory pointers, so behavior depends on LLDB file-spec interning. Assembly path treats `sourceReference` directly as an address.

## Test/build signals
Tests should cover column ranges, duplicate line entries, included files, missing symbols, invalid source references, and assembly ranges.
