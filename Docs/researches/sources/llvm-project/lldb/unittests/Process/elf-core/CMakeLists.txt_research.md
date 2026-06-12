# Research: sources/llvm-project/lldb/unittests/Process/elf-core/CMakeLists.txt

## Purpose
This CMake file defines the ELF core process unit-test target.

## Important APIs and Data Structures
It conditionally prepends `gettid.cpp` when the platform lacks `gettid`, then uses `add_lldb_unittest(ProcessElfCoreTests ThreadElfCoreTest.cpp ...)`. It links LLVM `Support`, LLDB core/host/symbol/target libraries, and the Linux platform, ELF core process, and process utility plugins.

## Control Flow
CMake probes `HAVE_GETTID`, builds a source list, creates the `ProcessElfCoreTests` executable, and links required libraries.

## Dependencies
Dependencies include process ELF core plugin code, Linux platform plugin, process utility plugin, LLDB support libraries, and optional `gettid` compatibility source.

## Integration Points
The file integrates ELF core thread note tests into the LLDB process test suite.

## Risks
Availability of `gettid` changes source composition. The target is Linux/ELF oriented and depends on plugin initialization working in unit-test context.

## Test/Build Signals
Successful build creates `ProcessElfCoreTests`. Passing tests signal ELF core note population and thread stop-reason behavior remain stable.
