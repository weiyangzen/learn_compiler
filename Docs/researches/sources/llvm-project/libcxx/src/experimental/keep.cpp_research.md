# Research: sources/llvm-project/libcxx/src/experimental/keep.cpp

## Purpose
Keeps the experimental library source set nonempty on configurations where other experimental sources are disabled.

## Important APIs/Data Structures
No public API is defined.

## Control Flow
The file intentionally compiles as an empty translation unit.

## Dependencies
No includes or runtime dependencies.

## Integration Points
Used by build systems that expect at least one source for an experimental target/library.

## Risks
Removing it can break archive or target generation in sparse configurations.

## Test/Build Signals
Experimental library target creation is the relevant build signal.
