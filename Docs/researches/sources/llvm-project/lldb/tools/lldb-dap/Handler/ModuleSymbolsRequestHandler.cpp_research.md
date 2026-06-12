# Research: sources/llvm-project/lldb/tools/lldb-dap/Handler/ModuleSymbolsRequestHandler.cpp

## Purpose
Implements custom `__lldb_moduleSymbols` request for paged symbol enumeration in a module.

## Important APIs/data structures
Uses `ModuleSymbolsArguments`, `ModuleSymbolsResponseBody`, `Symbol`, `SBModuleSpec`, `SBModule`, `SBSymbol`, UUID bytes, and file/load addresses.

## Control flow
Builds a module spec from module ID and/or module name, returns an empty response for an empty spec, finds the module, pages through symbols using `startIndex` and `count`, and converts symbol metadata into protocol symbols.

## Dependencies
Depends on `DAP`, `DAPError`, protocol DAP types, request framework, LLDB module/symbol/address APIs, LLDB UUID decoding, and LLVM errors.

## Integration points
Complements module listing and compile-unit requests for client-side module inspection.

## Risks
Invalid UUID strings reject the request. Symbol counts can be large, so paging matters for performance.

## Test/build signals
Tests should cover lookup by UUID, lookup by name, empty spec, invalid UUID, missing module, paging bounds, and symbols without valid addresses/names.
