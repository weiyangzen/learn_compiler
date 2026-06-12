# Research: sources/llvm-project/lldb/unittests/CMakeLists.txt

## Purpose
Defines the top-level LLDB unit-test build structure and helper functions.

## Important APIs/data structures
Creates `LLDBUnitTests`, adds it to `lldb-unit-test-deps`, configures include directories, defines `add_lldb_unittest` and `add_unittest_inputs`, and adds subdirectories for LLDB unit-test areas.

## Control flow
CMake sets up the aggregate target, applies optional compile flags, validates unit-test target naming, blocks non-SB API tests from linking `liblldb` or `lldbSBUtilityHelpers`, creates test executables, prepares `Inputs` directories, and descends into enabled subdirectories.

## Dependencies
Depends on LLVM/LLDB CMake infrastructure, variables such as `CXX_SUPPORTS_SUGGEST_OVERRIDE_FLAG`, platform checks, and LLDB debugserver configuration flags.

## Integration points
This is the integration hub for all listed unit-test subdirectories. It also enforces policy boundaries between normal internal unit tests and SB API tests.

## Risks
Policy checks can fail configuration if a test name does not end in `Tests` or a non-SB test links forbidden public API libraries. Platform guards mean API/DAP tests are skipped on Windows in this configuration.

## Test/build signals
Build signals include generation of the aggregate `LLDBUnitTests` target, per-test `Inputs` directories, and configured subdirectory targets.
