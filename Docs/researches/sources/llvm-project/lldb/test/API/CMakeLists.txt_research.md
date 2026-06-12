# Research: sources/llvm-project/lldb/test/API/CMakeLists.txt

## Purpose
Top-level CMake configuration for LLDB API tests, wiring lit suites, dotest arguments, platform-specific simulator suites, and the `check-lldb-api` target.

## Important APIs/Data Structures
- `add_lit_testsuites`, `add_python_test_target`, `add_lit_testsuite`, `LLDB_TEST_COMMON_ARGS`, `LLDB_TEST_EXECUTABLE`, `LLDB_TEST_COMPILER`, and related cache variables.
- `dotest.py`, lit, CMake cache entries, and generated test dependencies are the main data/control surfaces.

## Control Flow
CMake creates API test dependency targets, computes host/platform defaults, builds the common dotest argument list, and registers platform-specific and generic lit suites that invoke the Python test harness.

## Dependencies
- CMake statements include: add_custom_target(lldb-api-test-deps), add_dependencies(lldb-api-test-deps lldb-test-depends), add_lit_testsuites(LLDB-API, function(add_python_test_target name test_script args comment), set(LLDB_TEST_TRIPLE, set(LLDB_TEST_USER_ARGS, set(LLDB_TEST_COMMON_ARGS_VAR, set(LLDB_DEFAULT_TEST_EXECUTABLE "${LLVM_RUNTIME_OUTPUT_INTDIR}/lldb${CMAKE_EXECUTABLE_SUFFIX}"), set(LLDB_DEFAULT_TEST_DSYMUTIL "${LLVM_TOOLS_BINARY_DIR}/dsymutil${CMAKE_EXECUTABLE_SUFFIX}"), if(LLDB_TEST_MAKE).

## Integration Points
- Connects the repository build to the LLDB Python API test tree.
- Downstream Makefile-based test inferiors rely on the compiler/make settings configured here.

## Risks
- Incorrect test executable/compiler paths can make every API test fail.
- Platform conditionals for Apple simulators and Windows debug builds are sensitive to host configuration.
- Argument replacement for standalone vs monorepo builds can drift from dotest expectations.

## Test and Build Signals
- Configure LLDB with tests enabled and run `check-lldb-api` or one of the simulator-specific lit targets.
- Failures generally surface as lit/dotest invocation errors before individual Python assertions run.
