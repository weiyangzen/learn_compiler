# Research: sources/llvm-project/lldb/examples/interposing/darwin/fd_interposing/Makefile

## Purpose
This Makefile declares the Darwin file-descriptor interposing example as a dylib-only LLDB test/example build.

## Important APIs/Data Structures
The important variables are `LEVEL`, `DYLIB_NAME`, `DYLIB_ONLY`, and `DYLIB_CXX_SOURCES`. `DYLIB_NAME := FDInterposing` names the output library, `DYLIB_ONLY := YES` suppresses executable generation, and `DYLIB_CXX_SOURCES := FDInterposing.cpp` selects the single source file.

## Control Flow
The Makefile is declarative and delegates actual compilation and linking behavior to `../../../../test/make/Makefile.rules`. There are no local custom rules beyond setting the dylib-specific variables.

## Dependencies
It depends on the LLDB test make infrastructure and a Darwin-capable compiler/linker environment that can build a dylib using the source's dyld interposition APIs.

## Integration Points
The generated dylib is meant to be inserted into a Darwin process with `DYLD_INSERT_LIBRARIES`. Its behavior is implemented by `FDInterposing.cpp`.

## Risks
Because this file relies entirely on shared `Makefile.rules`, local build behavior depends on the surrounding LLDB test tree. Non-Darwin builds are unlikely to work because the source includes Darwin-only headers.

## Test/Build Signals
Running `make` in this directory should produce a `FDInterposing` dynamic library. A runtime signal is that setting `DYLD_INSERT_LIBRARIES` to the produced dylib logs descriptor operations from a test process.
