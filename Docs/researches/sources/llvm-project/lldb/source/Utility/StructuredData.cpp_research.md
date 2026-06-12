# Research: sources/llvm-project/lldb/source/Utility/StructuredData.cpp

## Purpose
Implements JSON parsing, serialization, path lookup, and human-readable descriptions for LLDB structured data objects. It maps LLVM JSON values into LLDB `StructuredData` object subclasses.

## Important APIs/Data Structures
Important functions include `StructuredData::ParseJSON`, `ParseJSONFromFile`, `IsRecordType`, internal `ParseJSONValue/Object/Array`, `Object::GetObjectForDotSeparatedPath`, `DumpToStdout`, subclass `Serialize`, and subclass `GetDescription`. Object types include dictionary, array, string, boolean, unsigned/signed integer, float, null, and generic pointer.

## Control Flow
Parsing delegates to LLVM JSON parsing, then recursively converts values. File parsing uses `MemoryBuffer::getFile` and populates `Status` on open or parse failure. Serialization writes arrays directly and dictionaries in sorted key order for stable output. Descriptions also sort dictionaries and indent nested arrays/dictionaries.

## Dependencies
Depends on `FileSpec`, `Status`, `Stream`, LLVM JSON, string extras, memory buffers, and output streams.

## Integration Points
Status serialization, trace packet support, plugin data, and command/API output can use these objects as a common dynamic JSON-like representation.

## Risks
`IsRecordType` assumes a non-null object pointer. Dot-separated path array handling is minimal and does not parse a closing bracket. Integer type choice depends on LLVM JSON accessors, so large numeric boundaries need coverage.

## Test/Build Signals
Tests should cover JSON primitives, nested dictionaries/arrays, parse failures, file open failures, sorted serialization, description indentation, null handling, generic pointer formatting, and dot/bracket path lookup behavior.
