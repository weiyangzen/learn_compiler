# Research: sources/llvm-project/lldb/tools/debugserver/source/JSONGenerator.h

## Purpose
`JSONGenerator.h` declares a write-only structured data builder for producing JSON strings. It is a stripped-down, debugserver-local counterpart to LLDB structured data, with additional support for gdb remote serial protocol binary escaping.

## Important APIs and Data Structures
- `JSONGenerator::Object` is the abstract base, with type tags, downcast helpers, `IsValid()`, `Clear()`, `Dump()`, and `DumpBinaryEscaped()`.
- Concrete nested classes: `Array`, `Integer`, `Float`, `Boolean`, `String`, `Dictionary`, `Null`, and `Generic`.
- Shared pointer aliases such as `ObjectSP`, `ArraySP`, and `DictionarySP` define ownership.
- `Array` preserves item order in a vector.
- `Dictionary` preserves insertion order in a vector of key/value pairs and has helper add methods for integer, float, string, bytes-as-hex, and boolean values.
- `String` and `Dictionary` implement binary escaping for `#`, `$`, `}`, and `*`.

## Control Flow
Callers build trees by creating objects and adding them to arrays or dictionaries. Dumping recursively emits JSON. The binary-escaped dump path recursively emits the same JSON structure but escapes protocol-sensitive characters. `Dictionary::GetValueForKey` scans the insertion-ordered vector linearly.

## Dependencies
The header uses `<iomanip>`, `<sstream>`, `<string>`, `<utility>`, and `<vector>`, and relies on `std::shared_ptr` even though `<memory>` is not explicitly included in this file.

## Integration Points
`MachProcess.h` returns `JSONGenerator::ObjectSP` from multiple dynamic-library, shared-cache, and dyld-state formatting APIs. This generator is suited to debugserver remote protocol packets where JSON payloads may require binary escaping.

## Risks
- JSON string escaping is incomplete for general JSON: it only escapes quotes, not backslashes or control characters.
- Dictionary keys in normal `Dump()` are not JSON-escaped except for direct surrounding quotes.
- `DumpBinaryEscaped()` for `Dictionary` emits `}` and then an escaped `}` terminator, which is protocol-specific and should not be treated as plain JSON output.
- `Generic::Dump` and `DumpBinaryEscaped` are only declared here; behavior depends on an external implementation.
- Linear dictionary lookup is fine for small objects but not optimized.

## Test and Build Signals
Tests should cover insertion order, nested array/dictionary dumping, bytes-to-hex formatting, binary escaping of protocol-sensitive characters, and distinction between plain JSON output and binary-escaped protocol output. Build signals include whether `<memory>` is transitively available where this header is included.
