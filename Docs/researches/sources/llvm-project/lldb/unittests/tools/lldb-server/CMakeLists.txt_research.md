# Research: sources/llvm-project/lldb/unittests/tools/lldb-server/CMakeLists.txt

## Purpose
Builds inferior helper executables and selects whether LLDBServerTests target debugserver or lldb-server.

## Important APIs/Data Structures
add_lldb_test_executable function, add_llvm_executable, set_output_directory, ALL_LLDB_TEST_EXECUTABLES, add_definitions, lldb_find_system_debugserver.

## Control Flow
The file defines a helper function to create test executables in the test binary directory, adds thread_inferior and environment_check, then sets LLDB_SERVER/LLDB_SERVER_IS_DEBUGSERVER definitions based on debugserver availability before adding the tests subdirectory.

## Dependencies
Depends on LLDB CMake macros, lldb-server/debugserver build options, executable suffix variables, and output-directory helpers.

## Integration Points
Provides helper inferior paths and compile-time server selection constants consumed by TestClient and LLGSTest.

## Risks
Server selection changes test behavior through preprocessor macros. Output directory and executable suffix definitions must match runtime path construction in TestBase.

## Test/Build Signals
Build signals include successful helper executable creation and propagation of ALL_LLDB_TEST_EXECUTABLES to the tests subdirectory.
