# Research: sources/llvm-project/lld/include/lld/Common/CommonLinkerContext.h

## Purpose
Defines the shared per-link context that collects LLD's formerly global common state for allocator, string saver, typed allocation instances, and error handling.

## Important APIs/Data Structures
`CommonLinkerContext` owns `BumpPtrAllocator`, `StringSaver`, `UniqueStringSaver`, `DenseMap<void *, SpecificAllocBase *>`, and `ErrorHandler`. Helpers include `commonContext`, templated `context<T>`, `hasContext`, `bAlloc`, `saver`, and `uniqueSaver`.

## Control Flow
A driver creates a context before parsing/linking. Common helpers allocate through it and report diagnostics through its `ErrorHandler`; `destroy` tears it down between in-process invocations.

## Dependencies
Depends on common error and memory headers plus LLVM string saver support.

## Integration Points
Used by all LLD drivers and common allocation/error paths, including MinGW's wrapper before it re-enters COFF.

## Risks
Only one active process-wide context is currently supported. Leaking state across repeated links or destroying while objects are still in use can break library embedding.

## Test/Build Signals
Unit tests for re-entry and driver lit tests exercise context creation/destruction. Builds catch allocator/error-handler declaration drift.
