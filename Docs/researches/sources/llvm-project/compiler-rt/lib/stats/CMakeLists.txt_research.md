# Research: sources/llvm-project/compiler-rt/lib/stats/CMakeLists.txt

## Purpose
Configures the compiler-rt sanitizer statistics runtimes.

## Important APIs/Data Structures
CMake variables `STATS_HEADERS`, `STATS_LIB_FLAVOR`, `STATS_LINK_LIBS`, and targets `clang_rt.stats` and `clang_rt.stats_client` are the key build APIs.

## Control Flow
The script selects shared stats runtime on Apple with weak sanitizer symbols and static elsewhere, then adds the process runtime from `stats.cpp` and the per-module client runtime from `stats_client.cpp`.

## Dependencies
Depends on compiler-rt CMake helpers, sanitizer common object libraries, supported architecture/OS variables, and sanitizer common flags/link flags.

## Integration Points
Integrates stats collection into compiler-rt build graph under the `stats` metatarget.

## Risks
Apple weak-symbol handling differs from other platforms; missing sanitizer common objects or unsupported OS/arch variables prevent target generation.

## Test/Build Signals
Build signals are `stats`, `clang_rt.stats`, and `clang_rt.stats_client` target creation for supported arches.
