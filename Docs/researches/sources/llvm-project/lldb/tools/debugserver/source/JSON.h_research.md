# Research: sources/llvm-project/lldb/tools/debugserver/source/JSON.h

## Purpose
`JSON.h` declares debugserver's lightweight JSON value hierarchy and recursive parser. It provides both an object model for writing JSON and a parser that returns shared pointers to parsed values.

## Important APIs and Data Structures
- `JSONValue` is the abstract base with `Kind`, `Write(std::ostream &)`, and `std::shared_ptr` alias `SP`.
- Concrete value types: `JSONString`, `JSONNumber`, `JSONTrue`, `JSONFalse`, `JSONNull`, `JSONObject`, and `JSONArray`.
- `JSONNumber` uses SFINAE constructors for unsigned integers, signed integers, and floating-point values, avoiding ambiguous overloads.
- `JSONObject` uses a `std::map` from keys to `JSONValue::SP`.
- `JSONArray` uses a `std::vector<JSONValue::SP>` and exposes `Elements()`.
- `JSONParser` derives from `StdStringExtractor` and exposes `GetToken` plus `ParseJSONValue`.

## Control Flow
The declared design is polymorphic: callers construct values and write them through `JSONValue::Write`, or parse text through `JSONParser::ParseJSONValue`. Parser helpers split tokenization from recursive parsing of objects and arrays.

## Dependencies
The header includes `StdStringExtractor.h`, integer headers, and C++ containers and ownership headers: `<map>`, `<memory>`, `<ostream>`, `<string>`, and `<vector>`.

## Integration Points
This header is the public surface for consumers that need a parseable JSON DOM. It can be used by protocol handlers or diagnostics that need to consume JSON text rather than only generate output.

## Risks
- `JSONArray::m_elements` is public despite having accessors, so invariants can be bypassed.
- Copy construction and assignment are disabled for concrete values, so ownership is intended through shared pointers.
- `JSONValue::Write` is non-const, limiting use with const DOM objects.
- `JSONString::GetData()` returns by value and is non-const.

## Test and Build Signals
Compile tests should instantiate `JSONNumber` from representative signed, unsigned, and floating-point types. API tests should confirm `classof` behavior, shared pointer ownership, object/array accessors, and parser compatibility with `StdStringExtractor`.
