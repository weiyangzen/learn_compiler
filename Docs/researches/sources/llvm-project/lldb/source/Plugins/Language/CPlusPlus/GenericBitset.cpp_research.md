# Research: sources/llvm-project/lldb/source/Plugins/Language/CPlusPlus/GenericBitset.cpp

## Purpose
Implements a generic synthetic children provider for std::bitset across libc++ and libstdc++ layouts.

## Important APIs/data structures
Defines GenericBitsetFrontEnd and the LibStdcppBitsetSyntheticFrontEndCreator and LibcxxBitsetSyntheticFrontEndCreator entry points. Important state includes m_elements cache, m_first storage ValueObject, bool CompilerType, target byte order/address size, and StdLib layout selector.

## Control flow
Update reads the bitset size from template argument zero, selects the backing member name (__first_ for libc++, _M_w for libstdc++), and allocates a child cache. GetChildAtIndex locates the storage word or array element, computes the bit offset, builds a one-byte bool DataExtractor, and returns a synthetic child named by index.

## Dependencies
Depends on LibCxx.h, LibStdcpp.h, TypeSystemClang, FormattersHelpers, Target, ValueObject, and LLVM optional/error utilities.

## Integration points
Formatter registration selects this creator for libc++ and libstdc++ bitsets, giving LLDB indexed bool children even though the library stores packed words.

## Risks
Correctness depends on template argument availability, storage member names, word bit size, target byte order, and valid memory reads. Very large bitsets allocate a cache slot per bit.

## Test/build signals
No local tests. Validate by building the plugin and inspecting bitsets of size 0, small single-word sizes, multiword sizes, and both standard-library layouts.
