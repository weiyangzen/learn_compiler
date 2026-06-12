# Research: sources/llvm-project/lldb/source/Plugins/Language/CPlusPlus/MsvcStlSmartPointer.cpp

## Purpose
Implements MSVC STL shared/weak pointer and unique_ptr summaries and synthetic children.

## Important APIs/data structures
Defines IsMsvcStlSmartPointer, MsvcStlSmartPointerSummaryProvider, MsvcStlSmartPointerSyntheticFrontEnd, its creator, IsMsvcStlUniquePtr, MsvcStlUniquePtrSummaryProvider, MsvcStlUniquePtrSyntheticFrontEnd, and its creator. Key fields are _Ptr, _Rep, _Uses, _Weaks, _Mypair._Myval2, and optional _Myval1 deleter.

## Control flow
Shared pointer summary dumps _Ptr then reads control-block counts from _Rep. The synthetic shared frontend desugars _Ptr to the template pointee type and exposes pointer/object children. Unique_ptr summary dumps _Mypair._Myval2. Its synthetic frontend clones _Myval2 as pointer and _Myval1 as deleter when present, with optional dereference child.

## Dependencies
Depends on Generic.h, MsvcStl.h, FormattersHelpers, TypeSynthetic, ValueObject, and LLVM ErrorExtras.

## Integration points
Provides MSVC smart pointer display in the C++ formatter registry, sharing GetDesugaredSmartPointerValue with other standard libraries.

## Risks
Layout-field detection can match non-smart-pointer types. Control-block weak count adjustment must match MSVC semantics. Unique_ptr deleter handling assumes _Myval1 only exists for non-empty deleters.

## Test/build signals
No local tests. Validate shared_ptr, weak_ptr, expired/null states, strong/weak counts, unique_ptr with/without deleter, and $$dereference$$ behavior.
