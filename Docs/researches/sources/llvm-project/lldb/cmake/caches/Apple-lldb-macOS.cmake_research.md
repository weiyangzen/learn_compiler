# Research: sources/llvm-project/lldb/cmake/caches/Apple-lldb-macOS.cmake

## Purpose
Provides the macOS distribution cache for Apple LLDB framework-style installation.

## Important APIs/Data Structures
- CMake cache variables set with `CACHE` and often `FORCE` define build defaults.
- It includes the base cache, enables framework build, disables default install rpath, skips strip by default, sets deployment and install locations, configures debug-info install prefix, and defines distribution components including debugserver and darwin-debug.

## Control Flow
The cache file is loaded by CMake with `-C` before project configuration. It seeds cache entries that later LLDB and LLVM CMake modules consume.

## Dependencies
Depends on neighboring cache files where included and on LLDB/LLVM CMake variables being interpreted during the subsequent configure.

## Integration Points
Integrates with `lldb/CMakeLists.txt`, `LLDBConfig.cmake`, framework packaging, distribution target generation, and install component selection.

## Risks
Cache presets can override user expectations because values are preloaded into the cache. Platform-specific install paths and component lists must match the intended distribution environment.

## Test/Build Signals
Signals are successful CMake configure using the cache, expected cache variable values in `CMakeCache.txt`, and generated distribution/install targets matching the component list.
