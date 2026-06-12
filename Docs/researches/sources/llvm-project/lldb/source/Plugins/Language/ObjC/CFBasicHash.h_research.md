# Research: sources/llvm-project/lldb/source/Plugins/Language/ObjC/CFBasicHash.h

## Purpose
This header defines the `CFBasicHash` helper class used by ObjC language formatters to inspect CoreFoundation basic hash containers. It provides a small API for updating from a target address and reading collection metadata.

## Important APIs/data structures
`CFBasicHash` exposes `Update`, `IsValid`, `IsMutable`, `IsMultiVariant`, `GetType`, `GetCount`, `GetKeyPointer`, and `GetValuePointer`. The nested templated `__CFBasicHash<T>` models the runtime base, `Bits` bitfields, and up to three pointer fields for 32-bit or 64-bit targets. `HashType` distinguishes set and dictionary style storage.

## Control flow
The header itself contains simple inline accessors and declarations. Runtime parsing is performed by `CFBasicHash.cpp`, including target memory reads and pointer-size-specific template dispatch.

## Dependencies
It includes `lldb/Target/Process.h` and `lldb/Target/Target.h`, and uses LLDB types such as `addr_t`, `ByteOrder`, `Address`, and `ExecutionContextRef`. It also depends on C++ `std::unique_ptr` via included LLDB headers or transitive includes.

## Integration points
The class is included by `NSDictionary.cpp` and `NSSet.cpp` to support CF-backed collection summary and synthetic providers. Its API hides the low-level `__CFBasicHash` layout from those higher-level collection formatters.

## Risks
The nested struct encodes private CoreFoundation layout and bitfield packing. Any mismatch between compiler bitfield layout and target ABI can cause wrong values. The fixed `pointers[3]` model matches current supported use but is not a general CFBasicHash implementation.

## Test/build signals
Build tests catch missing types or template declarations. Runtime formatter tests for CF dictionaries and sets indirectly validate this header's data contract and accessor behavior.
