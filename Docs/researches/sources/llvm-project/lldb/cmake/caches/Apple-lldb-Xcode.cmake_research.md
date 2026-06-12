# Research: sources/llvm-project/lldb/cmake/caches/Apple-lldb-Xcode.cmake

## Purpose
Provides an Xcode cache preset for Apple LLDB development builds.

## Important APIs/Data Structures
- CMake cache variables set with `CACHE` and often `FORCE` define build defaults.
- It includes the base cache, selects the Xcode generator, sets macOS deployment target, enables Xcode scheme generation and framework builds, disables LLVM modules, and records that the explicit Xcode cache was used.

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
