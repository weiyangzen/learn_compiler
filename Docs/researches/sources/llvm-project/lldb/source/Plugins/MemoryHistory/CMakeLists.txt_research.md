# Research: sources/llvm-project/lldb/source/Plugins/MemoryHistory/CMakeLists.txt

## Purpose
This CMake file declares the plugin kind for LLDB memory-history providers and includes the ASan memory-history subdirectory.

## Important APIs/data structures
The relevant build API is `set_property(DIRECTORY PROPERTY LLDB_PLUGIN_KIND MemoryHistory)`, followed by `add_subdirectory(asan)`.

## Control flow
During CMake configuration, the directory property is set before descending into `asan`, so libraries added under that subdirectory are categorized as `MemoryHistory` plugins.

## Dependencies
It depends on LLDB's CMake plugin infrastructure and the presence of the `asan` subdirectory.

## Integration points
This file connects `lldbPluginMemoryHistoryASan` to the broader LLDB plugin build. Plugin kind metadata is consumed by LLDB's build system for organization and generated plugin registration.

## Risks
If the property is omitted or moved below the subdirectory inclusion, generated plugin metadata may categorize descendants incorrectly. Adding new providers requires explicit `add_subdirectory` entries here.

## Test/build signals
A successful LLDB CMake configure should include the ASan memory-history target. Build failures in the ASan subdirectory surface through this parent inclusion.
