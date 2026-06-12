# Research: sources/llvm-project/compiler-rt/lib/asan_abi/asan_abi.cpp

## Purpose
This file provides stub implementations for the ASan stable ABI functions declared in `asan_abi.h`. The implementations are placeholders that perform no checks and mostly return neutral values.

## Important APIs/Data Structures
It defines C-linkage `__asan_abi_*` functions for global registration, dynamic initialization, memory intrinsics, initialization, reporting, load/store checks, poison queries, poisoning operations, stack/fake-stack operations, alloca handling, and fake-stack malloc/free.

## Control Flow
All functions return immediately. Pointer-returning functions return `NULL`, integer poison queries return `0`, and void functions do nothing.

## Dependencies
It includes `asan_abi.h` for declarations and types such as `bool` and `size_t`.

## Integration Points
The file is a reference or placeholder stable ABI implementation. The ABI shim in `asan_abi_shim.cpp` forwards traditional ASan symbols to functions with these names, so a real implementation would replace these stubs.

## Risks
Using these stubs as an actual ASan runtime would silently disable protection. Memory intrinsics returning `NULL` are especially unsafe if linked into executing instrumented code.

## Test/Build Signals
Build success confirms ABI declarations and definitions match. Functional ASan tests should not rely on these no-op implementations for real detection.
