# Research: sources/llvm-project/lldb/tools/lldb-dap/Handler/DataBreakpointInfoRequestHandler.cpp

## Purpose
Implements DAP `dataBreakpointInfo`, determining whether a variable, expression, or address can support a watchpoint.

## Important APIs/data structures
Uses `DataBreakpointInfoArguments`, `DataBreakpointInfoResponseBody`, `var_ref_t`, `SBValue`, `SBFrame`, `SBMemoryRegionInfo`, address/size encoded as `dataId`, and read/write access types.

## Control flow
Finds a variable from reference storage, evaluates an expression in a frame, or parses a raw address. It validates load address, byte size, and memory region permissions where available, then returns a data ID of `address/size`.

## Dependencies
Depends on `DAP`, `DAPError`, `EventHelper`, protocol types, request framework, LLDB address/memory APIs, and LLVM string conversion helpers.

## Integration points
Feeds `SetDataBreakpointsRequestHandler`, which consumes the returned `dataId` through `Watchpoint`.

## Risks
Expression evaluation can have side effects depending on LLDB behavior. Memory permission checks are backend-dependent and are not fatal when unsupported.

## Test/build signals
Tests should cover variables in memory, optimized-out variables, zero-size variables, expression pointers, raw address mode, invalid address strings, and unreadable regions.
