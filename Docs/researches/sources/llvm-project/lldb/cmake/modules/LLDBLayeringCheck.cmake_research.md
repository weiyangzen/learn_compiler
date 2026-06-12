# Research: sources/llvm-project/lldb/cmake/modules/LLDBLayeringCheck.cmake

## Purpose
Defines CMake properties and a checker for LLDB plugin dependency layering.

## Important APIs/Data Structures
- Properties: `LLDB_PLUGIN_KIND`, `LLDB_ACCEPTABLE_PLUGIN_DEPENDENCIES`, and `LLDB_TOLERATED_PLUGIN_DEPENDENCIES` for directories and targets.
- Function `check_lldb_plugin_layering` validates plugin target link dependencies and can generate a dependency graph.

## Control Flow
The checker reads global `LLDB_PLUGINS`, gets each plugin's kind and allowed/tolerated dependency kinds, scans `LINK_LIBRARIES` for plugin-to-plugin dependencies, emits errors for forbidden dependencies, and optionally writes `lldb-plugin-deps.dot`.

## Dependencies
Depends on plugin targets having properties set by their CMake files and on `add_lldb_library(... PLUGIN ...)` recording global plugin targets.

## Integration Points
Top-level LLDB CMake calls `check_lldb_plugin_layering()` after adding source/tools/docs. It enforces architectural boundaries across plugin categories.

## Risks
Missing or incorrect plugin kind properties can hide or misclassify dependencies. Tolerated dependencies are allowed but still represent architectural debt. Generated graph is optional and only available when enabled.

## Test/Build Signals
Configure-time errors indicate layering violations. Optional `lldb-plugin-deps.dot` is a diagnostic signal. Successful configure means declared plugin link dependencies satisfy the policy.
