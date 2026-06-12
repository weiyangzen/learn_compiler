# Research: sources/llvm-project/lldb/tools/debugserver/source/JSON.cpp

## Purpose
`JSON.cpp` implements a lightweight JSON DOM writer and parser for debugserver. It supports strings, numbers, booleans, nulls, objects, and arrays, plus convenience accessors for object fields.

## Important APIs and Data Structures
- `JSONString` stores `std::string` data and quotes double quotes during output.
- `JSONNumber` stores unsigned, signed, or double values in a tagged union and writes or converts them through `GetAsUnsigned`, `GetAsSigned`, and `GetAsDouble`.
- `JSONTrue`, `JSONFalse`, and `JSONNull` emit JSON literals.
- `JSONObject` stores a `std::map<std::string, JSONValue::SP>` and provides `SetObject`, `GetObject`, `GetObjectAsBool`, and `GetObjectAsString`.
- `JSONArray` stores a vector of `JSONValue::SP` and provides set, append, get, and count operations.
- `JSONParser` tokenizes and recursively parses object, array, scalar, and literal values from `StdStringExtractor`.

## Control Flow
Serialization dispatches through each subclass's `Write()` method. Object writing iterates map order and string-quotes keys; array writing preserves vector order. Parsing starts with `ParseJSONValue()`, obtains a token from `GetToken()`, then dispatches to object, array, numeric conversion, string, literal, or null construction. Object parsing expects string keys followed by colons and recursively parsed values. Array parsing parses a value, then expects comma or closing bracket.

## Dependencies
The implementation includes `JSON.h`, `StringConvert.h`, `<cassert>`, `<climits>`, `<iomanip>`, and `<sstream>`. It relies on `StdStringExtractor` methods such as `SkipSpaces`, `GetChar`, `PeekChar`, and `DecodeHexU8`.

## Integration Points
This code provides generic JSON parse/write support for debugserver features that exchange structured data. It is separate from `JSONGenerator.h`, which is a write-oriented generator for structured output and remote protocol binary escaping.

## Risks
- String writing only escapes double quotes; other JSON metacharacters such as backslash and control characters are not fully escaped.
- Unicode escape parsing only handles code points fitting in `char`; wider values become parse errors.
- Object parsing accepts commas in a permissive way and does not strictly enforce all JSON grammar edge cases.
- Number tokenization does not enforce all JSON numeric constraints, such as leading zero restrictions.
- `JSONObject` uses `std::map`, so serialized key order is sorted rather than insertion order.
- `GetAsUnsigned` and `GetAsSigned` conversions can wrap or truncate across stored numeric types.

## Test and Build Signals
Useful tests include round-tripping simple objects and arrays, malformed token errors, floats with exponents, negative integers, escaped string characters, missing closing delimiters, object bool/string accessors, and null pointer rejection in object/array setters.
