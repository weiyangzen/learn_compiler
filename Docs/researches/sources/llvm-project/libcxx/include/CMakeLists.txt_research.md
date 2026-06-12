# Research: sources/llvm-project/libcxx/include/CMakeLists.txt

## Purpose
Enumerates libc++ headers for generated include trees and install/copy rules.

## Important APIs/Data Structures
- Important visible symbols and knobs include cache/config variables: `files`, `LIBCXX_CONFIG_SITE_MODULE_ENTRY`, `_all_includes`, `src`, `dst`.

## Control Flow
CMake evaluates the file top to bottom: cache variables and helper functions are defined first, then later statements register sources, configure tests, or add subdirectories.

## Dependencies
- Depends on libc++ configuration macros, namespace/header guard conventions, and the internal headers listed above.

## Integration Points
- Integrated through libc++ internal headers and public standard headers such as `<algorithm>`.

## Risks
Main risk is integration drift with the build or include path that consumes this file.

## Test/Build Signals
- Successful CMake configure/build and downstream lit tests that consume this file are the primary signal.
