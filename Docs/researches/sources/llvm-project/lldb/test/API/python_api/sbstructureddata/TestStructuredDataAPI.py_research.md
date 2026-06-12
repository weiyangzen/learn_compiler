# Research: sources/llvm-project/lldb/test/API/python_api/sbstructureddata/TestStructuredDataAPI.py

## Purpose
- This Python LLDB API test belongs to the requested subset for SBStructuredData scalar, array, dictionary, and script round-trip APIs.
- It provides direct LLDB API assertions, a helper provider, build wiring, or an executable/object fixture consumed by adjacent tests.
- Scope note: this report is based only on `sources/llvm-project/lldb/test/API/python_api/sbstructureddata/TestStructuredDataAPI.py` from the supplied file list.

## Important APIs/Data Structures
- `TestStructuredDataAPI`
- `TestStructuredDataAPI.test`
- `TestStructuredDataAPI.structured_data_api_test`
- `TestStructuredDataAPI.invalid_struct_test`
- `TestStructuredDataAPI.dictionary_struct_test`
- `TestStructuredDataAPI.string_struct_test`
- `TestStructuredDataAPI.uint_struct_test`
- `TestStructuredDataAPI.sint_struct_test`
- `TestStructuredDataAPI.double_struct_test`
- `TestStructuredDataAPI.bool_struct_test`
- `TestStructuredDataAPI.array_struct_test`
- `TestStructuredDataAPI.test_round_trip_scalars`
- `TestStructuredDataAPI.test_dynamic`
- `TestStructuredDataAPI.test_round_trip_int`
- `TestStructuredDataAPI.test_round_trip_float`
- `TestStructuredDataAPI.test_iterate_array`
- `TestStructuredDataAPI.test_iterate_dictionary`
- `TestStructuredDataAPI.test_getitem_array`
- `TestStructuredDataAPI.test_getitem_dictionary`
- `SBError`
- `SBScriptObject`
- `SBStream`
- `SBStructuredData`
- `eScriptLanguagePython`
- `eStructuredDataTypeArray`
- `eStructuredDataTypeBoolean`
- `eStructuredDataTypeDictionary`
- `eStructuredDataTypeFloat`
- `eStructuredDataTypeGeneric`
- `eStructuredDataTypeInteger`
- `eStructuredDataTypeInvalid`
- `eStructuredDataTypeNull`
- `eStructuredDataTypeSignedInteger`
- `eStructuredDataTypeString`

## Control Flow
- Test execution is organized around `TestStructuredDataAPI`.
- Primary flow enters `TestStructuredDataAPI.test`, `TestStructuredDataAPI.structured_data_api_test`, `TestStructuredDataAPI.invalid_struct_test`, `TestStructuredDataAPI.dictionary_struct_test`, `TestStructuredDataAPI.string_struct_test`, `TestStructuredDataAPI.uint_struct_test`, `TestStructuredDataAPI.sint_struct_test`, `TestStructuredDataAPI.double_struct_test` to build targets, launch or attach, stop, inspect LLDB objects, and assert outcomes as applicable.

## Dependencies
- Imports `lldb`, `lldbsuite.test.decorators:*`, `lldbsuite.test.lldbtest:*`, `lldbsuite.test:lldbutil`, `json`.

## Integration Points
- Integrates with `lldbsuite.test.lldbtest.TestBase` conventions for artifacts, assertions, commands, and teardown.
- Exercises LLDB Python bindings: `SBError`, `SBScriptObject`, `SBStream`, `SBStructuredData`, `eScriptLanguagePython`, `eStructuredDataTypeArray`, `eStructuredDataTypeBoolean`, `eStructuredDataTypeDictionary`, `eStructuredDataTypeFloat`, `eStructuredDataTypeGeneric`, `eStructuredDataTypeInteger`, `eStructuredDataTypeInvalid`.

## Risks
- No unusual risk markers beyond normal LLDB API-test brittleness were visible.

## Test and Build Signals
- Contains 401 lines and 66 assertion/expectation text markers.
- Explicitly marks or includes no-debug-info behavior.
