# Research: sources/llvm-project/lldb/tools/lldb-dap/Handler/LocationsRequestHandler.cpp

## Purpose
Implements custom `locations` request for resolving declaration or pointed-to value locations from an encoded location reference.

## Important APIs/data structures
Uses `LocationsArguments`, `LocationsResponseBody`, `UnpackLocation`, `var_ref_t`, `SBValue`, `SBDeclaration`, `SBAddress`, `SBLineEntry`, and protocol `Source`.

## Control flow
Unpacks the reference into variable reference and location kind. For value locations, validates pointer/reference type, reads the target address from value data, resolves a line entry, and returns source/line/column. For declaration locations, returns the variable declaration source location.

## Dependencies
Depends on `DAP`, `DAPError`, event/JSON/LLDB utilities, protocol utilities, request framework, and LLDB declaration/address/line APIs.

## Integration points
Consumes location references produced by evaluation/variable formatting and variable reference storage.

## Risks
Invalid or stale variable references fail. Value locations are only meaningful for pointer/reference types and require debug info for line mapping.

## Test/build signals
Tests should cover invalid references, pointer value locations, non-pointer rejection, missing line entries, declaration locations, and source path resolution failure.
