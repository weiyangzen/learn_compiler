# Research: sources/llvm-project/lldb/source/Plugins/Language/CPlusPlus/LibCxxMap.cpp

## Purpose
Implements libc++ std::map/std::multimap synthetic children and iterator synthetic children.

## Important APIs/data structures
Defines MapEntry, MapIterator, LibcxxStdMapSyntheticFrontEnd, LibCxxMapIteratorSyntheticFrontEnd, and their creators. Important fields include __tree_, __begin_node_, __size_ or old __pair3_, __node_pointer, __value_, and pair wrappers __cc_/__cc.

## Control flow
Update locates the libc++ tree and node pointer type. CalculateNumChildren reads size through new or old compressed-pair layout. GetChildAtIndex walks the tree in order using a cached MapIterator, casts iter pointers to node pointers, extracts __value_, unwraps pair helper fields, and returns indexed children. Iterator Update unwraps __i_.__ptr_ to a pair child.

## Dependencies
Depends on LibCxx.h, TypeSystemClang, FormattersHelpers, Target, DataBufferHeap, Endian, Status, Stream, ValueObject, ValueObjectConstResult, and LLVM ErrorExtras.

## Integration points
Feeds LLDB's libc++ map and map-iterator formatter registrations, exposing map elements as indexed std::pair children and iterator first/second children.

## Risks
Tree traversal is sensitive to node layout, parent/left/right offsets, depth limits, old compressed-pair ABI, and corrupted trees. Iterator cache can become invalid after Update boundaries.

## Test/build signals
No local tests. Runtime coverage should include empty/single/multiple maps, multimap, iterator display, old/new libc++ layouts, corrupted tree protection, and first/second lookup.
