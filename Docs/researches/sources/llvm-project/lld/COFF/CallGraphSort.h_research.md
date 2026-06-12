# Research: sources/llvm-project/lld/COFF/CallGraphSort.h

## Purpose

`CallGraphSort.h` declares the COFF backend's call-graph profile section-ordering API.

## Important APIs and Data Structures

It forward-declares `SectionChunk` and `COFFLinkerContext`, includes `llvm/ADT/DenseMap.h`, and declares `llvm::DenseMap<const SectionChunk *, int> computeCallGraphProfileOrder(COFFLinkerContext &ctx)`.

## Control Flow

The header contains no runtime control flow. It exposes the computation implemented in `CallGraphSort.cpp` to layout code.

## Dependencies

It depends on LLVM `DenseMap` and COFF backend types. Include guards prevent duplicate declarations.

## Integration Points

COFF writer/layout code can include this header to request profile-guided section order without depending on implementation details such as clusters or union-find state.

## Risks

The return type encodes ordering as integer priorities keyed by `SectionChunk *`; callers must handle missing sections. Changing the signature affects layout integration and tests.

## Test and Build Signals

Signals include successful compilation of users and passing call-graph-ordering tests that link against the implementation.
