# Research: sources/llvm-project/lldb/unittests/tools/CMakeLists.txt

## Purpose
Conditionally includes LLDB tool unit tests, currently the lldb-server tests.

## Important APIs/Data Structures
LLDB_TOOL_LLDB_SERVER_BUILD, LLVM_USE_SANITIZER, add_subdirectory.

## Control Flow
If lldb-server is enabled and the build is not using AddressSanitizer, CMake descends into the lldb-server unittest directory.

## Dependencies
Depends on top-level LLDB/LLVM CMake options.

## Integration Points
Gates tool-level tests out of unsupported configurations, especially ASan builds where these tests are disabled.

## Risks
The sanitizer regex is broad and excludes any Address sanitizer configuration. If LLDB_TOOL_LLDB_SERVER_BUILD is false, all nested reports' tests are omitted.

## Test/Build Signals
Configuration-time inclusion or exclusion of the lldb-server test subtree.
