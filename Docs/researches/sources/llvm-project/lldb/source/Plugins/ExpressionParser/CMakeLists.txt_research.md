# Research: sources/llvm-project/lldb/source/Plugins/ExpressionParser/CMakeLists.txt

## Purpose
This CMake file sets the plugin kind for expression parsers and includes the Clang expression-parser subdirectory.

## Important APIs and Data Structures
It uses `set_property(DIRECTORY PROPERTY LLDB_PLUGIN_KIND ExpressionParser)` and `add_subdirectory(Clang)`. The directory property classifies plugin targets below this directory.

## Control flow
During CMake configuration, the directory property is applied before descending into `Clang`, so the Clang expression parser target is built under the expression-parser plugin category.

## Dependencies
This file has no direct library dependencies; it delegates actual source and link dependency declaration to the Clang subdirectory.

## Integration points
It is the parent build entry for LLDB expression-parser plugins and connects the Clang expression parser into the larger plugin build.

## Risks
If the directory property is removed or moved after the subdirectory call, generated plugin metadata may classify expression-parser plugins incorrectly. If `add_subdirectory(Clang)` is omitted, the Clang parser implementation is not built.

## Test/build signals
Signals include CMake generating the Clang expression-parser target and LLDB being able to register/use the Clang expression parser in expression evaluation tests.
