# Research: sources/llvm-project/cmake/Modules/FindPrefixFromConfig.cmake

## Purpose
This module generates CMake code for installed `*Config.cmake` files to compute an installation prefix. It supports relocatable packages by walking up from the config file location when the config path is relative to the install prefix.

## Important APIs/data structures
- Function: `find_prefix_from_config(out_var prefix_var path_to_leave)`.
- Produces a string of CMake code in `out_var`.
- Uses `CMAKE_INSTALL_PREFIX` only for absolute `path_to_leave`.

## Control flow
- If `path_to_leave` is absolute, generated code directly sets `prefix_var` to the configure-time install prefix.
- If relative, generated code starts from `CMAKE_CURRENT_LIST_FILE`, resolves it, then appends one `get_filename_component(... PATH)` per path component plus a sentinel.
- Semicolons in the internal list are converted to newlines before returning through `PARENT_SCOPE`.

## Dependencies
- Depends on CMake string/list processing and `get_filename_component`.
- Depends on callers knowing the installed relative path of their config file.

## Integration points
- Used while generating LLVM-style package config files that must remain relocatable in binary distributions.
- The generated code is embedded into config files consumed by downstream CMake projects.

## Risks
- Incorrect `path_to_leave` component counts generate a wrong prefix.
- Absolute paths intentionally sacrifice relocatability.
- The function returns code text, not a computed path, so callers must insert it into generated files correctly.

## Test/build signals
- Configure signal: generated config files contain prefix-computation code matching the configured install layout.
- Downstream signal: `find_package` from a moved install tree resolves installed files relative to the new prefix.
