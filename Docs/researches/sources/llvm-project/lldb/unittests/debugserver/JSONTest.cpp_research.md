# Research: sources/llvm-project/lldb/unittests/debugserver/JSONTest.cpp

## Purpose
Tests debugserver's JSON parser and value hierarchy for strings, numbers, booleans, null, objects, and arrays.

## Important APIs/Data Structures
JSONParser, JSONValue, JSONString, JSONNumber, JSONTrue, JSONFalse, JSONNull, JSONObject, JSONArray, classof, GetData, GetAsSigned, GetAsUnsigned, GetAsDouble.

## Control Flow
Helpers parse JSON text, check the resulting dynamic value type, and run type-specific assertions. The main test covers valid values, nested object/array access, and malformed string/number inputs returning null.

## Dependencies
Depends on debugserver JSON.h, gtest, and gmock matchers.

## Integration Points
Validates debugserver's local JSON parser used for protocol/configuration payloads independent of LLVM's StructuredData.

## Risks
The parser behavior is minimal and exact; malformed cases like unterminated strings and multi-dot numbers are expected to fail cleanly.

## Test/Build Signals
Gtest/gmock assertions verify parse success, null failure, numeric conversions, and container element access.
