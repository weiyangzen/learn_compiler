# Research: sources/llvm-project/lldb/source/Plugins/Language/ObjC/CFBasicHash.cpp

## Purpose
This file implements `CFBasicHash`, a helper used by ObjC/CF collection formatters to read CoreFoundation's `__CFBasicHash` layout from target memory. It provides count and key/value pointer access for CF-backed dictionaries and sets.

## Important APIs/data structures
The key methods are `Update`, `IsValid`, `GetCount`, `GetKeyPointer`, `GetValuePointer`, and the private templated `UpdateFor`. The class stores either a 32-bit or 64-bit `__CFBasicHash<T>` snapshot, target pointer size, byte order, address, execution context, mutability flag, multi-variant flag, and hash type.

## Control flow
`Update` rejects invalid addresses, records the execution context, gets pointer size and byte order from the target architecture, and dispatches to `UpdateFor<uint32_t>` or `UpdateFor<uint64_t>`. `UpdateFor` rejects non-host-endian targets, reads the runtime base and bits section, derives mutability, multi status, and type from bitfields, computes pointer count, and reads the trailing pointer array. `GetCount` returns used buckets for non-multi hashes and currently returns zero for multi variants. Pointer accessors return selected key/value pointer arrays from the stored snapshot.

## Dependencies
The implementation depends on `CFBasicHash.h`, LLDB `ExecutionContextRef`, `Target`, `Process`, `Address`, `Status`, and endian helpers. It assumes host and target byte order match before directly reading target bytes into local bitfield structs.

## Integration points
`NSDictionary.cpp` uses `CFBasicHash` for `__CFDictionary`, `__NSCFDictionary`, and `CFDictionaryRef` summaries and synthetic children. `NSSet.cpp` uses it for `__NSCFSet` and `CFSetRef`. The helper centralizes the private CF hash parsing shared by those formatters.

## Risks
The biggest risk is direct mapping of target memory into host C++ bitfield structs; the implementation explicitly refuses cross-endian targets but remains compiler-layout-sensitive. Multi-variant hashes are not supported for counts. Unsupported pointer sizes fail. CoreFoundation layout changes can invalidate bitfield meanings or pointer offsets.

## Test/build signals
Tests should validate 32-bit and 64-bit CF dictionary/set snapshots, invalid addresses, cross-endian refusal, non-multi counts, key pointer and value pointer extraction, and multi-variant fallback. Build signal is plugin compilation; runtime signal is correct CF-backed collection summaries and children.
