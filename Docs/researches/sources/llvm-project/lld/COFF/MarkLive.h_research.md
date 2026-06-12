# Research: sources/llvm-project/lld/COFF/MarkLive.h

## Purpose
`MarkLive.h` declares the COFF garbage-collection liveness pass entry point.

## Important APIs and Data Structures
It forward-declares `COFFLinkerContext` and declares `void markLive(COFFLinkerContext &ctx);`.

## Control Flow
The caller invokes `markLive` after symbols/chunks are created and before passes that rely on `live` bits, such as ICF and writing.

## Dependencies
The header includes LLD common LLVM aliases and otherwise avoids implementation dependencies.

## Integration Points
This header connects the COFF link pipeline to the reachability implementation in `MarkLive.cpp`.

## Risks
The interface assumes liveness state is stored in context-owned symbols/chunks and does not return a separate result. Call ordering is therefore critical.

## Test and Build Signals
Build issues would be simple declaration mismatches. Behavioral tests are associated with `MarkLive.cpp` and `/opt:ref`.

