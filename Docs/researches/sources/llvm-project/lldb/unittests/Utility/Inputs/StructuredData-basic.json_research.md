# Research: sources/llvm-project/lldb/unittests/Utility/Inputs/StructuredData-basic.json

## Purpose
Provides the minimal structured-data JSON input fixture: a top-level array containing three integer values.

## Important APIs/Data Structures
The file is raw JSON data, not C++ code. It supplies an array value `[1, 2, 3]` for LLDB structured-data parsing tests registered by the Utility CMake target.

## Control Flow
There is no executable control flow. Runtime tests read this file through test input plumbing and parse it as structured data.

## Dependencies
Registered by `add_unittest_inputs(UtilityTests ...)` in the local CMake file. Consumers are structured-data tests outside this listed subset.

## Integration Points
Acts as a fixture for JSON array parsing and fixture lookup under the `UtilityTests` runtime directory.

## Risks
Because it is intentionally tiny, edits can accidentally change the fixture from array-oriented to object/scalar-oriented coverage. Formatting is not important, but JSON validity is.

## Test/Build Signals
Build signal comes from input registration; test signal is successful JSON parse and expected array contents in structured-data tests.
