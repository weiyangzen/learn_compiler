# Research: sources/llvm-project/lldb/unittests/Core/CMakeLists.txt

## Purpose
Defines the main LLDB Core unit-test executable and its source list.

## Important APIs/data structures
Uses `add_lldb_unittest(LLDBCoreTests ...)` with core test sources such as debugger, communication, diagnostics, data dumping, mangling, modules, plugins, progress, source management, telemetry, and additional core tests not in this work item. Links LLVM `Support` and `Telemetry` plus LLDB core/host/symbol/plugin/helper libraries.

## Control flow
CMake creates one test target containing many Core-focused gtest files and links all shared dependencies needed by those tests.

## Dependencies
Depends on LLDB core, host, symbol, utility helper libraries, object-file plugins for ELF/Mach-O/PECOFF, C++ language plugin, MacOSX platform plugin, symtab symbol plugin, and LLVM testing support.

## Integration points
Integrated by the top-level unittests CMake file. This target is the build container for all listed Core test reports.

## Risks
The broad dependency list means unrelated Core tests can require plugin libraries even if an individual test is small. Adding a new Core test may need updates here if it uses new plugin surfaces.

## Test/build signals
Build signal is successful `LLDBCoreTests` target creation/linkage. Runtime signal is the combined Core gtest executable passing.
