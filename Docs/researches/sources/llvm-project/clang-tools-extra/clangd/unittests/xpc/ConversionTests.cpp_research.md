# Research: sources/llvm-project/clang-tools-extra/clangd/unittests/xpc/ConversionTests.cpp

## Purpose
Tests round-trip conversion between LLVM JSON values and XPC messages.

## Important APIs/data structures
Uses `json::Value`, `json::Object`, `jsonToXpc`, `xpcToJson`, and gtest `EXPECT_TRUE`.

## Control flow
The single test iterates over representative JSON values including booleans, numbers, strings, arrays, nulls, and objects, converts each JSON value to XPC and back, and checks equality.

## Dependencies
Depends on `xpc/Conversion.h`, LLVM JSON support, gtest, and platform XPC support.

## Integration points
Validates the conversion layer used by `XPCTransport` and the XPC test client.

## Risks
The conversion serializes JSON as a string payload, so numeric formatting and JSON parser behavior matter. Memory ownership of returned XPC objects is not tested here.

## Test/build signals
Passing `JsonXpcConversionTest.JsonToXpcToJson` confirms supported JSON values survive the conversion boundary.
