# Research: sources/llvm-project/lldb/unittests/Utility/Inputs/StructuredData-nested.json

## Purpose
Provides a nested structured-data JSON fixture focused on arrays of dictionaries and nested dictionary values.

## Important APIs/Data Structures
The fixture is a top-level object with `my_dict`, whose value is an array containing dictionaries with numeric fields, a dictionary nested under `four`, and a scalar integer element.

## Control Flow
No executable flow exists. The file is parsed by test code that validates nested structured-data traversal.

## Dependencies
Registered through `add_unittest_inputs` in the local `CMakeLists.txt`; used by structured-data tests elsewhere in `UtilityTests`.

## Integration Points
Supports LLDB JSON parsing tests that need nested containers rather than flat objects.

## Risks
The mixed array element types are likely intentional. Reordering or renaming keys could invalidate tests that address exact paths.

## Test/Build Signals
Signals are fixture availability and successful structured-data parsing/traversal of nested array/object content.
