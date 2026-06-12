# Research: sources/llvm-project/lldb/source/Host/macosx/cfcpp/CFCMutableDictionary.cpp

## Purpose
Implements `CFCMutableDictionary`, a CoreFoundation dictionary RAII wrapper with typed convenience setters for numeric and string values.

## Important APIs/Data Structures
- Inherits `CFCReleaser<CFMutableDictionaryRef>`.
- Query APIs include `GetCount`, `GetCountOfKey`, `GetCountOfValue`, `GetKeysAndValues`, `GetValue`, and `GetValueIfPresent`.
- `Dictionary(bool can_create)` lazily creates the backing mutable dictionary.
- Typed helpers create `CFNumber` or `CFCString` values for signed/unsigned integers, double, and C strings.

## Control Flow
Raw `AddValue`/`SetValue` validate/create the dictionary and call CoreFoundation add/set functions. Typed methods allocate a temporary `CFNumberRef` or string wrapper, then delegate to add/set. Removal and replacement directly call CFDictionary mutation APIs if the dictionary exists.

## Dependencies
Depends on `CFCMutableDictionary.h`, `CFCString.h`, CoreFoundation dictionary/number APIs, and `CFCReleaser`.

## Integration Points
Used by macOS host launch and bundle/support code when building CoreFoundation dictionaries. It is included in the CoreFoundation wrapper umbrella.

## Risks
The typed unsigned helpers rely on available CoreFoundation number types and platform-sized conversions. Add versus set semantics differ: `CFDictionaryAddValue` fails/asserts for duplicate keys while set replaces. Error information is reduced to bool.

## Test/Build Signals
Tests should cover lazy creation, duplicate add behavior, set/replace/remove, each numeric width, string conversion, and null dictionary accessors.
