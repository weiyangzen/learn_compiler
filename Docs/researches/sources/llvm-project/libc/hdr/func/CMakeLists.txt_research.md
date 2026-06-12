# Research: sources/llvm-project/libc/hdr/func/CMakeLists.txt

## Purpose
This CMake file registers proxy header libraries for standalone libc allocation function declarations.

## Important APIs/Data Structures
Important CMake entry points and targets include `aligned_alloc`, `malloc`, `realloc`, `free`.

## Control Flow
It uses the same proxy-header mechanism as the type headers, mapping `malloc`, `free`, `realloc`, and `aligned_alloc` proxies to the common declarations and full-build dependencies they require.

## Dependencies
Referenced llvm-libc dependency targets include `libc.hdr.stdlib_overlay`, `libc.hdr.types.size_t`, `libc.include.stdlib`.

## Integration Points
This file is part of llvm-libc's build graph; downstream generated headers or fuzzer executables depend on the targets declared here.

## Risks
Allocation function prototypes must match the public ABI exactly; dependency drift can break generated header composition in full-build mode.

## Test/Build Signals
CMake configure success, target generation, and successful builds of the named header/fuzzer targets are the primary signals. For fuzzer files, successful sanitizer/libFuzzer linkage is also significant.
