# Research: sources/llvm-project/lldb/cmake/modules/FindPythonAndSwig.cmake

## Purpose
Finds Python 3 interpreter/development libraries and SWIG together for LLDB Python support.

## Important APIs/Data Structures
- Defines macro `FindPython3`; variables include `PYTHONANDSWIG_FOUND`, `Python3_LIBRARIES`, `Python3_INCLUDE_DIRS`, `Python3_EXECUTABLE`, `Python3_RPATH`, and warning policy for Windows debug/SWIG/Python versions.
- Uses `find_package_handle_standard_args` where applicable to expose a standard CMake package result.

## Control Flow
The module first honors manually provided variables when possible, otherwise runs CMake discovery commands, marks internal cache entries advanced, and reports a found/not-found result.

## Dependencies
Depends on CMake find/check modules and the host system's installed development packages or tools.

## Integration Points
Consumed by `LLDBConfig.cmake` through `add_optional_dependency`, which turns package discovery into `LLDB_ENABLE_*` feature decisions.

## Risks
Manual variables can be incomplete. Platform-specific library names and paths can miss nonstandard installations. A found interpreter/tool without matching headers/libraries can break later build phases.

## Test/Build Signals
Configure output showing the package found status is the primary signal. Subsequent compilation/linking of LLDB features using the package validates that include/library variables are sufficient.
