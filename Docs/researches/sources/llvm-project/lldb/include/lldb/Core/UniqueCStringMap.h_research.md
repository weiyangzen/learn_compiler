# Research: sources/llvm-project/lldb/include/lldb/Core/UniqueCStringMap.h

## Purpose
Implements a compact sorted map from `ConstString` keys to values, optimized for unique string identities and duplicate-key retrieval.

## Important APIs/Data Structures
The template stores `Entry { ConstString cstring; T value; }` in a vector. APIs include append/insert-style operations, sort, exact key lookup, regex lookup, value retrieval by index, unchecked indexed access, `GetValues`, and `GetSize`. `Compare` orders entries by `ConstString` identity.

## Control Flow
Users populate entries, sort them, then perform binary/equal-range lookups by `ConstString` or scan for regex matches. Duplicate keys can map to multiple values.

## Dependencies
Uses `ConstString`, `RegularExpression`, LLVM sort utilities, vectors, and template value type `T`.

## Integration Points
Symbol/name indexes can use it where string interning makes pointer-style `ConstString` comparison efficient.

## Risks
Lookups assume sorted state when binary-search helpers are used. Unchecked accessors require valid indexes. Regex matching scans all entries.

## Test/Build Signals
Tests should cover sorting, duplicate keys, regex lookup, invalid indexes, and value/reference retrieval for representative `T` types.
