# Research: sources/llvm-project/lldb/unittests/Utility/Inputs/StructuredData-full.json

## Purpose
Provides a mixed-type structured-data JSON fixture with arrays, dictionaries, booleans, integer, null, string, and floating-point values.

## Important APIs/Data Structures
The fixture is a JSON object containing `Array`, `Dictionary`, `Integer`, `Null`, `String`, `TrueBool`, and `FalseBool` entries. It supports coverage of LLDB structured-data JSON value kinds.

## Control Flow
There is no code control flow. Tests load the file and traverse parsed structured-data nodes.

## Dependencies
Registered as a `UtilityTests` input in `CMakeLists.txt`; consumed by structured-data parsing tests outside this file list.

## Integration Points
Exercises fixture delivery for JSON dictionaries and nested arrays/objects in LLDB utility tests.

## Risks
Key names and value types are part of fixture expectations. Changing `3.14`, boolean/null placement, or dictionary shape can break consumers even if the JSON remains valid.

## Test/Build Signals
Successful registration and parse indicate the test input was copied and the structured-data parser handles all represented primitive/container kinds.
