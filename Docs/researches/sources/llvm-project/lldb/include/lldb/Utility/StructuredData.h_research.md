# Research: sources/llvm-project/lldb/include/lldb/Utility/StructuredData.h

## Purpose
Defines LLDB's schema-neutral structured data model for JSON/plist-like values. It represents arrays, dictionaries, numeric values, booleans, strings, nulls, and opaque generic pointers, and provides parsing and serialization entry points.

## Important APIs/Data Structures
The central type is `lldb_private::StructuredData`, with nested `Object`, `Array`, `Dictionary`, `Integer`, `Float`, `Boolean`, `String`, `Null`, and `Generic` classes. Objects are held through `std::shared_ptr` aliases such as `ObjectSP`, `ArraySP`, and `DictionarySP`. `Dictionary` stores an `llvm::StringMap<ObjectSP>` and `Array` stores `std::vector<ObjectSP>`.

## Control Flow
Consumers parse JSON through `ParseJSON` or `ParseJSONFromFile`, inspect `Object::GetType`, downcast with `GetAs*`, and retrieve values through typed helpers. Serialization dispatches virtually through `Object::Serialize`; description/dump paths wrap that serialization in LLDB streams.

## Dependencies
Depends on LLVM JSON, `StringRef`, `StringMap`, LLDB `FileSpec`, `Stream`, `Status`, and `lldb::StructuredDataType`.

## Integration Points
This header is the bridge between remote packet/config JSON and LLDB's internal object model. It is used wherever LLDB needs typed-but-schema-flexible structured payloads.

## Risks
Typed accessors silently return defaults or failure values, so missing-key and wrong-type cases can be easy to ignore. Integer templates cast without range checking. `Generic` stores raw `void *` and has external lifetime assumptions.

## Test/Build Signals
Useful tests should cover JSON parse/serialize round trips, dictionary/array typed retrieval, null validity, signed/unsigned integer behavior, and failure defaults. Build failures usually indicate missing LLVM JSON or enum definitions.
