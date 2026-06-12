# Research: sources/llvm-project/lldb/include/lldb/Utility/UUID.h

## Purpose
Defines LLDB's variable-length UUID/build-id representation, including parsing, formatting, random generation, and DenseMap support.

## Important APIs/Data Structures
`UUID` stores bytes in `llvm::SmallVector<uint8_t, 20>`, treating all-zero byte sequences as invalid. It includes a CodeView PDB 7.0 record adapter, comparison operators, `GetAsString`, `SetFromStringRef`, `DecodeUUIDBytesFromString`, and `Generate`. LLVM `DenseMapInfo<UUID>` is specialized.

## Control Flow
Constructors normalize invalid all-zero input. Consumers parse strings into bytes, format bytes for display, compare UUIDs, or use them as DenseMap keys.

## Dependencies
Uses LLVM `ArrayRef`, `StringRef`, endian wrappers, `Error`, and LLDB `Stream`.

## Integration Points
Used for module identities, symbol files, build IDs, debug info matching, and remote/module cache lookups.

## Risks
Invalid UUID equals empty byte storage, which must not be confused with a real zero-valued identifier. Variable byte lengths require callers to avoid assuming RFC-4122-only 16-byte UUIDs.

## Test/Build Signals
Tests should cover all-zero invalidation, CodeView conversion, separator variants, partial decoding, ordering, hashing, and 20-byte build IDs.
