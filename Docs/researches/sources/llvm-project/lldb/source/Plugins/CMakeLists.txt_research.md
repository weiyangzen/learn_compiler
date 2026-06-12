# Research: sources/llvm-project/lldb/source/Plugins/CMakeLists.txt

## Purpose
Defines the top-level LLDB plugin build tree and generates the compiled plugin-definition include used by LLDB initialization.

## Important APIs and Data Structures
Uses many `add_subdirectory` calls for plugin families, reads the global `LLDB_PLUGINS` property, constructs `LLDB_ENUM_PLUGINS`, handles special ordering variables for `ProcessWindowsCommon` and `ProcessGDBRemote`, calls `configure_file` for `Plugins.def.in`, and stores `LLDB_PLUGINS_INCLUDE_DIR`.

## Control flow
CMake descends into each plugin family, allowing child targets to register themselves in the global plugin list. After collection, it strips the `lldbPlugin` prefix from each plugin target, emits macro lines for normal plugins and script-interpreter plugins, applies explicit process-plugin ordering exceptions, generates `Plugins.def`, and publishes the binary include directory globally.

## Dependencies
Depends on every listed plugin subdirectory and LLDB's CMake plugin-registration infrastructure. It has conditional dependency on `LLDB_ENABLE_PROTOCOL_SERVERS` for the `Protocol` subdirectory.

## Integration points
This is the central integration point between individual plugin CMake targets and LLDB's generated static plugin registry. The generated `Plugins.def` is consumed by code outside this file to enumerate plugin initialization macros.

## Risks
Plugin ordering matters for process plugins, as shown by explicit Windows/GDB remote handling. Missing subdirectories remove entire plugin families. Incorrect string manipulation of target names would generate invalid plugin macro names.

## Test/Build Signals
Successful CMake configuration should generate `Plugins.def` in the build tree and set `LLDB_PLUGINS_INCLUDE_DIR`. Build/runtime signals include expected plugins appearing in static plugin initialization and script-interpreter plugins using the script-specific macro.
