# Research: sources/llvm-project/lldb/unittests/Utility/StructuredDataTest.cpp

## Purpose
Tests StructuredData JSON/string objects, description rendering modes, nested dictionary/array output, and JSON parsing from files.

## Important APIs/Data Structures
StructuredData::String, ParseJSON, ParseJSONFromFile, ObjectSP, StreamString, Status, TestUtilities::GetInputFilePath, GetDescription.

## Control Flow
The tests create objects or parse JSON, request compact or full descriptions, and compare exact StreamString output. The file test checks a missing path first, then parses a known JSON fixture and dumps it.

## Dependencies
Depends on lldb/Utility/StructuredData.h, StreamString, Status, TestingSupport/TestUtilities.h, llvm/Support/Path.h, and gtest.

## Integration Points
StructuredData backs JSON packet payloads, settings, plugin responses, and diagnostic formatting; this file anchors both parse and rendering behavior.

## Risks
Exact JSON formatting expectations can be brittle if pretty-print defaults change. File parsing relies on test input path configuration outside this source.

## Test/Build Signals
Gtest coverage includes null-object handling, nested data, full description labels, and parse-from-file success/failure signals.
