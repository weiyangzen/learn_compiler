# Research: sources/llvm-project/lldb/examples/darwin/heap_find/heap/Makefile

## Purpose
This Makefile builds the Darwin heap-search helper library `libheap.dylib` from `heap_find.cpp`. The dylib is meant to be loaded into an LLDB inferior with `process load` so its exported helper functions can be called from LLDB expressions.

## Important APIs/Data Structures
The important variables are `ARCH`, `CFLAGS`, `CXX`, `EXE`, and `DSYM`. `ARCH` defaults to `x86_64`; `CFLAGS` adds the architecture, DWARF debug info, and `-O0`; `CXX` is discovered through `xcrun -find clang++`; `EXE` defaults to `libheap.dylib`; and `DSYM` tracks the debug-symbol bundle name for cleanup.

## Control Flow
The default target builds `$(EXE)` from `heap_find.cpp` by invoking clang++ with `-dynamiclib`, `-lobjc`, and an install name of `@executable_path/libheap.dylib`. The `all` target depends on the dylib, and `clean` removes both the dylib and its `.dSYM` bundle.

## Dependencies
The build depends on Xcode command-line tools, Darwin dynamic library support, Objective-C runtime linkage through `-lobjc`, and the local `heap_find.cpp` source file. It is not a portable LLVM test makefile; it is a small standalone Darwin build script.

## Integration Points
The produced `libheap.dylib` integrates with LLDB by being loaded into the debugged process. Once present in the inferior, LLDB expressions can call helper functions such as `find_pointer_in_heap`, `find_cstring_in_heap`, and `find_block_for_address` implemented in `heap_find.cpp`.

## Risks
The default architecture is fixed to `x86_64`, which can be wrong for arm64 macOS targets unless overridden. The install name assumes executable-relative loading and may not match all debugging layouts. The build uses Darwin-only tools and libraries, so it is not expected to work on Linux or Windows.

## Test/Build Signals
A direct build signal is running `make` in this directory and observing creation of `libheap.dylib`. Functional validation requires loading the dylib in LLDB with `process load` and calling an exported function from the expression parser in a Darwin process.
