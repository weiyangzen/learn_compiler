# Research: sources/llvm-project/libcxxabi/include/CMakeLists.txt

## Purpose
Copies and installs libc++abi public headers into the generated include tree and install tree.

## Important APIs/Data Structures
The `files` list contains `__cxxabi_config.h` and `cxxabi.h`. Targets include `generate-cxxabi-headers`, interface library `cxxabi-headers`, and install helper targets.

## Control Flow
For each header, an `add_custom_command` copies the source to `LIBCXXABI_GENERATED_INCLUDE_DIR` if different. A custom target depends on all copied headers. The interface library depends on generated headers and exposes the source include directory. If header installation is enabled, install rules and stripped/no-op install targets are added.

## Dependencies
Uses CMake file-copy/install commands and top-level variables for generated/include install directories.

## Integration Points
`src/CMakeLists.txt` links object libraries against `cxxabi-headers`, and install targets depend on header installation when enabled.

## Risks
Generated headers can become stale if custom command dependencies are incomplete, though each listed source header is a dependency. Interface include directories use the source path rather than generated path.

## Test/Build Signals
Build output includes "Copying CXXABI header ..." messages. Install components include `cxxabi-headers`.
