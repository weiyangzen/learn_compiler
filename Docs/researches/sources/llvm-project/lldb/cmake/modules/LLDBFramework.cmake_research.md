# Research: sources/llvm-project/lldb/cmake/modules/LLDBFramework.cmake

## Purpose
Configures `liblldb` as `LLDB.framework` for Apple framework builds and arranges framework metadata, output directories, resources, headers, vendor Clang headers, install rpath, and post-install processing.

## Important APIs/Data Structures
- Sets `liblldb` target properties such as `FRAMEWORK`, `FRAMEWORK_VERSION`, `OUTPUT_NAME`, bundle identifiers, version strings, Info.plist, and output directory.
- Creates `liblldb-resource-headers` and adds dependencies on staged headers and generated SB API enum headers.

## Control Flow
The module logs framework paths, applies target properties for macOS or embedded Apple layouts, redirects output directories, attaches Darwin post-install dSYM/strip steps, sets deployment attributes, creates header symlink on non-embedded builds, copies Clang resource headers, and appends install rpath.

## Dependencies
Depends on `liblldb`, framework variables from `LLDBConfig.cmake`, staged header targets, optional `clang-resource-headers`, and helper functions from `AddLLDB.cmake`.

## Integration Points
Used when `LLDB_BUILD_FRAMEWORK` is on. It integrates library build output with Apple framework packaging and tests that expect build-tree framework resources.

## Risks
Framework layout differs for embedded Apple targets. Missing Clang resource headers produce warnings or bad runtime behavior. Symlink creation is skipped on embedded layouts. Incorrect rpath affects installed framework discovery.

## Test/Build Signals
Signals include generated `LLDB.framework`, headers/resources inside the framework, copied Clang includes, and Darwin install steps for dSYM/strip when not skipped.
