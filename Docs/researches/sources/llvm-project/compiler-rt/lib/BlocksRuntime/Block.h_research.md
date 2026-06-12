# Research: sources/llvm-project/compiler-rt/lib/BlocksRuntime/Block.h

## Purpose

`Block.h` is the public BlocksRuntime header for copying and releasing Apple/Clang block objects.

## Important APIs/Data Structures

The public functions are `_Block_copy(const void *aBlock)` and `_Block_release(const void *aBlock)`. The convenience macros `Block_copy(...)` and `Block_release(...)` preserve the caller's expression type around the raw runtime calls.

## Control Flow

Client code calls `Block_copy()` to create or retain a heap-backed block and later calls `Block_release()` to drop that reference. The runtime decides whether the input is already heap/global/stack-backed.

## Dependencies

The header has no external includes. It conditionally defines `BLOCK_EXPORT` and uses `extern "C"` for C++ consumers.

## Integration Points

Compiler-generated and manually written block-using code includes this header to manage block lifetime across C, Objective-C, and C++ boundaries.

## Risks

Every copy that returns a retained heap block must be paired with release. The macros use `__typeof__`, so non-Clang/GNU-like compilers may need compatibility handling.

## Test/Build Signals

Build signals include C and C++ inclusion and successful linkage with BlocksRuntime. Runtime signals include stack blocks copying to heap, global blocks not being freed, and reference counts releasing heap blocks at the right time.
