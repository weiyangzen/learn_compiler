# Research: sources/llvm-project/lldb/source/Plugins/Language/ObjC/NSSet.h

## Purpose
This header declares NSSet formatter APIs and extension registries for additional set-like classes in the LLDB Objective-C language plugin.

## Important APIs/data structures
It declares the templated `NSSetSummaryProvider<cf_style>`, `NSSetSyntheticFrontEndCreator`, and `NSSet_Additionals`. `NSSet_Additionals` exposes maps from `ConstString` class names to summary callbacks and synthetic front-end callbacks.

## Control flow
The header has no executable formatter logic. It provides declarations and static registry accessors implemented in `NSSet.cpp`.

## Dependencies
It depends on LLDB type summary and synthetic formatter APIs, `ConstString`, `Stream`, and `ValueObject`. The callback map types rely on LLDB formatter type definitions and C++ map support.

## Integration points
Formatter registration includes this header to bind NSSet/CFSet classes to summary and synthetic providers. Other plugin code can register additional set-like class handlers through `NSSet_Additionals`.

## Risks
Template declaration and explicit instantiation in `NSSet.cpp` must stay synchronized. The mutable global registries can be affected by registration order or duplicate class-name keys.

## Test/build signals
Build validation catches declaration mismatches. Runtime tests should verify both built-in set formatting and additional summary/synthetic callback dispatch.
