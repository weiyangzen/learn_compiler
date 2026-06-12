# Research: sources/llvm-project/lldb/source/Plugins/Language/CPlusPlus/LibCxxUnorderedMap.cpp

## Purpose
Implements synthetic children for libc++ unordered_map/unordered_multimap/unordered set-like hash table layouts and their iterators.

## Important APIs/data structures
Defines LibcxxStdUnorderedMapSyntheticFrontEnd, LibCxxUnorderedMapIteratorSyntheticFrontEnd, and creators. Important fields include __table_, __first_node_/__p1_, __size_/__p2_, __next_, __hash_, __value_, anonymous union wrapping, node and element CompilerTypes, and pair wrappers __cc_/__cc.

## Control flow
Update resolves table, node type, element type, first node, and count. GetChildAtIndex lazily walks the singly linked hash node chain, dereferences/casts nodes, unwraps value storage variants, caches values, and returns indexed data children. Iterator Update unwraps __i_ to a node pointer and clones a pair child.

## Dependencies
Depends on LibCxx.h, TypeSystemClang, FormattersHelpers, Target, ConstString, DataBufferHeap, Endian, Status, Stream, ValueObject, and LLVM StringRef/Error utilities.

## Integration points
Provides libc++ unordered associative container display and iterator first/second access in the LLDB C++ formatter category.

## Risks
Hash node layout changed across libc++ revisions, requiring fallbacks. Corrupt chains, null next pointers, wrong node casts, old compressed-pair layouts, and anonymous-union wrapping are major failure points.

## Test/build signals
No local tests. Runtime coverage should include unordered_map, unordered_multimap, unordered_set-like cases, empty/non-empty containers, iterator display, old/new layouts, and anonymous union value wrapping.
