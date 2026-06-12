# Research: sources/llvm-project/bolt/include/bolt/Passes/InstrumentationSummary.h

## Purpose
Defines the POD-style metadata format passed from the instrumentation pass to the runtime library. It describes function CFGs, direct and indirect call locations, counters, edge descriptions, string table contents, and symbol references.

## Important APIs/Data Structures
`LocDescription`, `CallDescription`, `IndCallDescription`, `IndCallTargetDescription`, `EdgeDescription`, `InstrumentedNode`, `EntryNode`, `FunctionDescription`, and `InstrumentationSummary` are serialization-facing containers. They use primitive fields, vectors of primitive-like structs, and pointers only where runtime/linking metadata requires symbolic resolution.

## Control Flow
The instrumentation pass fills a `FunctionDescription` per function, appends location/counter/string data into `InstrumentationSummary`, and passes the aggregate to runtime-library setup for binary emission and later counter interpretation.

## Dependencies
Depends only on lightweight LLVM containers and forward declarations of `MCSymbol` and `BinaryFunction`, keeping the metadata header independent from the full pass implementation.

## Integration Points
The runtime library maps this metadata from the binary to reconstruct CFG/call information and infer counts for edges without explicit counters. Profile-writing code uses names and offsets from these structures to generate fdata records.

## Risks
The comments state these structs are part of a serialization format; field order, type width, or POD assumptions are compatibility-sensitive. Pointer members must be resolved or meaningful only in the producing process as intended by the runtime setup.

## Test/Build Signals
Signals include successful compilation of runtime metadata consumers, stable binary layout of serialized records, valid function descriptions for instrumented functions, and generated fdata that maps counters back to expected function names and offsets.
