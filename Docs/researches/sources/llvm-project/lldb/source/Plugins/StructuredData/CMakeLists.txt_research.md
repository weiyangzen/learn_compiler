# Research: sources/llvm-project/lldb/source/Plugins/StructuredData/CMakeLists.txt

## Purpose

`StructuredData/CMakeLists.txt` defines the CMake plugin category for LLDB structured-data plugins and includes the DarwinLog structured-data plugin subdirectory.

## Important APIs/data structures

- `set_property(DIRECTORY PROPERTY LLDB_PLUGIN_KIND StructuredData)` marks this directory's LLDB plugins as `StructuredData` kind.
- `add_subdirectory(DarwinLog)` adds the DarwinLog plugin build rules.

## Control flow

CMake processes this file when configuring LLDB plugins. It first sets the directory property so nested plugin definitions inherit the structured-data kind, then descends into the `DarwinLog` subdirectory where the actual plugin target and generated property files are declared.

## Dependencies

- LLDB's CMake plugin infrastructure must understand `LLDB_PLUGIN_KIND`.
- The `DarwinLog` subdirectory must contain a valid `CMakeLists.txt`.

## Integration points

- Parent LLDB build files include this directory as part of plugin configuration.
- `DarwinLog/CMakeLists.txt` consumes the plugin kind when defining `lldbPluginStructuredDataDarwinLog`.

## Risks

- If the directory property is missing or wrong, generated plugin metadata or install grouping can misclassify structured-data plugins.
- Removing `add_subdirectory(DarwinLog)` would silently drop the DarwinLog structured-data plugin from the build.

## Test/build signals

- CMake configure output should include the DarwinLog subdirectory.
- LLDB plugin target lists should include `lldbPluginStructuredDataDarwinLog`.
- Build failures here are usually CMake-level errors about unknown properties/macros or a missing subdirectory.
