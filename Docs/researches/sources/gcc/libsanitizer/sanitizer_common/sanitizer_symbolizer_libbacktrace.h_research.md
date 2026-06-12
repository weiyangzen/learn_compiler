# Research: sources/gcc/libsanitizer/sanitizer_common/sanitizer_symbolizer_libbacktrace.h

## Purpose
This header declares the libbacktrace-based symbolizer tool and the compile-time feature toggles controlling its availability. It is the public internal interface between platform symbolizer setup and the libbacktrace implementation.

## Important APIs/Data Structures
`LibbacktraceSymbolizer` derives from `SymbolizerTool` and declares `get`, `SymbolizePC`, `SymbolizeData`, and `Demangle`. The header also normalizes `SANITIZER_LIBBACKTRACE` and `SANITIZER_CP_DEMANGLE` defaults to `0` when not provided by the build.

## Control Flow
The header itself has no runtime logic. It simply defines the contract that the `.cpp` file fulfills and that platform initialization code can request.

## Dependencies
It depends on platform/common sanitizer headers, internal allocation, and `sanitizer_symbolizer_internal.h`. Availability is determined entirely by compile-time macros.

## Integration Points
Platform symbolizer initialization can call `LibbacktraceSymbolizer::get` and add the result to the `Symbolizer` tool list. The inherited `SymbolizerTool` interface keeps it compatible with the broader fallback chain.

## Risks
Because the header exposes compile-time feature macros, different build environments can change whether the tool exists at all without changing source code. Callers must therefore handle `get` returning null.

## Test/Build Signals
The primary signal is whether the build enables `SANITIZER_LIBBACKTRACE` and successfully links libbacktrace. Runtime tests should also verify that a non-null tool actually symbolizes when inserted.
