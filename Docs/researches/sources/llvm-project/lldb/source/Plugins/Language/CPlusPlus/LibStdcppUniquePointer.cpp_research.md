# Research: sources/llvm-project/lldb/source/Plugins/Language/CPlusPlus/LibStdcppUniquePointer.cpp

## Purpose
Implements libstdc++ std::unique_ptr summary and synthetic children.

## Important APIs/data structures
Defines LibStdcppUniquePtrSyntheticFrontEnd, LibStdcppUniquePtrSyntheticFrontEndCreator, and LibStdcppUniquePointerSummaryProvider. Important storage members are _M_t, optional nested _M_t for newer libstdc++, tuple child zero for pointer, and child one for deleter.

## Control flow
GetTuple finds the tuple-like storage. Update creates a temporary libstdc++ tuple frontend, clones child zero as pointer, and conditionally clones child one as deleter only when tuple storage is larger than the pointer. GetChildAtIndex exposes pointer, deleter, and dereferenced object. Summary dumps the pointer through shared smart-pointer helper logic.

## Dependencies
Depends on LibStdcpp.h, FormattersHelpers, TypeSynthetic, ConstString, ValueObject, LLVM ErrorExtras, and standard memory/vector.

## Integration points
Registered for libstdc++ unique_ptr and reuses LibStdcppTupleSyntheticFrontEndCreator for tuple decomposition.

## Risks
Tuple layout and no_unique_address/empty deleter size inference are ABI-sensitive. CalculateNumChildren returns one even if pointer extraction failed, which can expose an empty child in malformed layouts.

## Test/build signals
No local tests. Validate unique_ptr with null/non-null pointer, custom empty/non-empty deleters, new and old _M_t layouts, and $$dereference$$ lookup.
