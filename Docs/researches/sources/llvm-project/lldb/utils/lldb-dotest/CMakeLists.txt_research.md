# Research: sources/llvm-project/lldb/utils/lldb-dotest/CMakeLists.txt

## Purpose
Configures the lldb-dotest wrapper script and installs/builds supporting Python test-suite resources.

## Important APIs/Data Structures
configure_file, add_custom_target, add_lldb_tool_subdirectory-style variables, install(PROGRAMS), LLVM_EXTERNALIZE_DEBUGINFO_SKIP_STRIP.

## Control Flow
The CMake file prepares a generated lldb-dotest script from lldb-dotest.in with substituted paths/options, arranges target dependencies, and installs or copies it according to build configuration.

## Dependencies
Depends on LLDB test-suite path variables, Python-related build settings, CMake install support, and lldb-dotest.in.

## Integration Points
Provides the command-line entry point used to run LLDB's Python test suite from build and install trees.

## Risks
Path substitution and install-tree relocation are sensitive to build layout. Incorrect Python executable or suite paths can make the wrapper unusable.

## Test/Build Signals
Build/configuration output is the generated lldb-dotest script; runtime signal is successful delegation to dotest.py.
