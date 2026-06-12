# Research: sources/llvm-project/lldb/source/Plugins/Language/CPlusPlus/MsvcStlAtomic.cpp

## Purpose
Implements MSVC STL std::atomic summary and synthetic child support.

## Important APIs/data structures
Defines MsvcStlAtomicSyntheticFrontEnd, MsvcStlAtomicSyntheticFrontEndCreator, MsvcStlAtomicSummaryProvider, and IsMsvcStlAtomic. Important fields are _Storage, template argument zero or nested value_type, and the synthetic Value child.

## Control flow
Update finds _Storage and resolves the atomic element type from the template argument or value_type fallback for PDB. GetChildAtIndex casts storage to that type and clones it as Value. Summary obtains the synthetic child and reuses its summary string.

## Dependencies
Depends on MsvcStl.h, TypeSynthetic, ValueObject, Stream/TypeSummary through the header, and LLVM ErrorExtras.

## Integration points
Registered for MSVC atomic types so LLDB displays the stored object instead of _Storage implementation bytes.

## Risks
Casting raw _Storage to T assumes ABI-compatible storage and sufficient debug info. Summary fails if the synthetic value is missing or the underlying T has no summary.

## Test/build signals
No local tests. Validate atomic scalars and types with custom summaries, PDB fallback via value_type, missing _Storage, and Value child lookup.
