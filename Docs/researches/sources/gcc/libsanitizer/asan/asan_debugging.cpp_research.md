# Research: sources/gcc/libsanitizer/asan/asan_debugging.cpp

## Purpose
This file provides debugger-facing helper functions for querying ASan's view of a pointer. It lets LLDB/GDB or external callers locate a pointer's region kind, recover heap alloc/free stacks, and fetch the current shadow-memory mapping constants.

## Important APIs/Data Structures
The main exported interfaces are `__asan_locate_address`, `__asan_get_alloc_stack`, `__asan_get_free_stack`, and `__asan_get_shadow_mapping`. Internally, `FindInfoForStackVar` parses a stack frame description into `StackVarDescr` entries, while `AsanGetStack` converts `AsanChunkView` metadata into a copied stack trace and thread id.

## Control Flow
`__asan_locate_address` constructs an `AddressDescription` and then branches by resolved kind: shadow, heap, stack, global, or invalid heap. It fills the optional region name/address/size outputs accordingly, using frame parsing for stack locals and global metadata for symbol names. The alloc/free stack helpers first resolve the heap chunk, then use stored alloc/free stack ids to copy stack PCs into the caller buffer.

## Dependencies
The file depends on `asan_allocator.h` for chunk lookup, `asan_descriptions.h` for address classification, `asan_thread.h` and `sanitizer_stackdepot.h` for stack ownership and retrieval, and mapping/report headers for constants and parsing helpers.

## Integration Points
This code is a consumer of the reporting metadata built by `asan_allocator.cpp`, `asan_descriptions.cpp`, and stack parsing code in `asan_stack.*`. It exposes C ABI hooks likely used by debugger scripts and by tests that introspect allocator state without triggering a full ASan report.

## Risks
The stack-local naming path depends on successfully parsing compiler-generated frame descriptions; malformed or changed frame encodings degrade the helper quietly. Heap stack retrieval also depends on the chunk still being valid and on alloc/free tids being preserved in metadata.

## Test/Build Signals
This file is part of `libasan.la` and exports stable debugger-oriented interfaces. Its strongest runtime signals are precise string results from `__asan_locate_address` and successful stack extraction for heap pointers; there are no standalone tests embedded here.
