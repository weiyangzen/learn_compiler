# Research: sources/llvm-project/lldb/source/Plugins/Language/CPlusPlus/LibCxx.h

## Purpose
Declares the public formatter surface for libc++ support in LLDB's C++ language plugin.

## Important APIs/data structures
Declares helper functions for compressed pairs and std-template matching, string/string_view/wstring summaries, slice arrays, smart pointers, std::function, ordering categories, span, chrono, and many SyntheticChildrenFrontEnd creators. It also declares LibcxxSharedPtrSyntheticFrontEnd and LibcxxUniquePtrSyntheticFrontEnd state/classes.

## Control flow
The header contains declarations and class method contracts only. Runtime behavior is implemented across LibCxx.cpp and specialized files such as LibCxxVector.cpp, LibCxxMap.cpp, LibCxxVariant.cpp, and others.

## Dependencies
Includes TypeSynthetic, lldb-forward, ConstString, Stream, TypeSummary, ValueObject, and LLVM ADT references.

## Integration points
Serves as the central include for all libc++ formatter TUs and for formatter registration code that binds type names to summary and synthetic providers.

## Risks
Because it aggregates many provider declarations, mismatched signatures or missing creator declarations break registration/linkage across multiple libc++ formatter files.

## Test/build signals
Build signal is successful compilation/linkage of the CPlusPlus plugin. Runtime test coverage should span every declared provider family: strings, containers, iterators, smart pointers, variants, atomics, chrono, valarray/proxy arrays, and ranges views.
