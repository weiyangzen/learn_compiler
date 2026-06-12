# Research: sources/llvm-project/lldb/tools/lldb-dap/Handler/SetExceptionBreakpointsRequestHandler.cpp

## Purpose
Handles DAP `setExceptionBreakpoints` for language exception filters.

## Important APIs/data structures
Uses `SetExceptionBreakpointsArguments`, `SetExceptionBreakpointsResponseBody`, `ExceptionBreakpoint`, filter IDs, filter options, and conditions.

## Control flow
Starts with every known exception filter marked unset. It enables filters listed in `filters`, enables conditional filters from `filterOptions`, removes those from the unset set, and clears any remaining exception breakpoints.

## Dependencies
Depends on `DAP`, `EventHelper`, protocol requests, request framework, LLVM string refs, and standard set.

## Integration points
Uses exception breakpoints populated by `DAP::PopulateExceptionBreakpoints`; stopped events and exception info use the same filters for reason text and exception IDs.

## Risks
Unknown filters are silently ignored. `filterOptions` is preferred over older exception options; clients relying on unsupported option shapes may not get expected behavior.

## Test/build signals
Tests should cover enabling/disabling filters, conditions, unknown filters, clearing omitted filters, and exception stop reporting.
