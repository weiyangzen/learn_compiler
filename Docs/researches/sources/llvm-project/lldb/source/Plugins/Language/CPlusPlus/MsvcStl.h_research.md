# Research: sources/llvm-project/lldb/source/Plugins/Language/CPlusPlus/MsvcStl.h

## Purpose
Declares MSVC STL formatter detection, summaries, and synthetic frontend creators.

## Important APIs/data structures
Exports string and string_view detectors/providers, ordering providers, smart/unique pointer providers, tuple/vector/list/optional/variant/atomic/unordered/tree/map/deque/span detectors and creators. It templates string providers over StringPrinter::StringElementType.

## Control flow
Declaration-only. Runtime behavior is distributed across MsvcStl.cpp and specialized files for smart pointers, atomics, deques, spans, lists, and other MSVC STL containers.

## Dependencies
Includes TypeSynthetic, lldb-forward, StringPrinter, Stream, TypeSummary, and ValueObject.

## Integration points
Formatter registration uses these declarations to attach MSVC STL types to their summary and synthetic providers, including PDB-friendly detector functions.

## Risks
Large API surface means mismatches across implementation files cause link failures or unregistered formatters. Detector functions are layout-based and can collide with user types sharing implementation field names.

## Test/build signals
Build signal is successful compilation/linkage of all MSVC STL formatter files. Runtime validation should cover each declared provider family under MSVC debug info and PDB-like missing template arguments.
