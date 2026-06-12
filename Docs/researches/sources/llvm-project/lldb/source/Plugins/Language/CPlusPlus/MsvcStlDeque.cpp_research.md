# Research: sources/llvm-project/lldb/source/Plugins/Language/CPlusPlus/MsvcStlDeque.cpp

## Purpose
Implements synthetic children for MSVC STL std::deque.

## Important APIs/data structures
Defines MsvcStlDequeSyntheticFrontEnd, IsMsvcStlDeque, and MsvcStlDequeSyntheticFrontEndCreator. Important data includes _Mypair._Myval2, _Map, _Mapsize, _Myoff, _Mysize, static _Block_size, element type/size, and execution context.

## Control flow
Update resolves storage, reads _Block_size as a static field, reads map/offset/map-size/size, derives element type from template argument or _Map pointee for PDB, and caches all addressing parameters. GetChildAtIndex computes the two-level deque address using ((_idx + _Myoff) / _Block_size) % _Mapsize and reads the block pointer from process memory.

## Dependencies
Depends on MsvcStl.h, FormattersHelpers, TypeSynthetic, LLDBLog, ValueObject, Process memory APIs, and LLVM ErrorExtras.

## Integration points
Registered for MSVC deque so the segmented storage appears as contiguous indexed children.

## Risks
Address calculation is highly layout-sensitive. Invalid map size, unreadable block pointers, missing _Block_size, PDB type gaps, or stale deque storage can fail child creation.

## Test/build signals
No local tests. Validate empty, one-block, multi-block, wrapped-offset deques, PDB fallback type resolution, and invalid map memory handling.
