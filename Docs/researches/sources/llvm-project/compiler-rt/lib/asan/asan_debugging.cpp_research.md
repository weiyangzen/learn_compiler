# Research: sources/llvm-project/compiler-rt/lib/asan/asan_debugging.cpp

## Purpose

`asan_debugging.cpp` implements debugger-oriented ASan interface functions for locating an address, retrieving allocation/free stack traces, and exposing the shadow mapping.

## Important APIs/Data Structures

Public interface functions are `__asan_locate_address()`, `__asan_get_alloc_stack()`, `__asan_get_free_stack()`, and `__asan_get_shadow_mapping()`. Internal helpers are `FindInfoForStackVar()` and `AsanGetStack()`.

## Control Flow

`__asan_locate_address()` builds an `AddressDescription`, classifies the address as shadow, heap, stack, global, or heap-invalid, fills optional name/region output fields, and returns a static region-kind string. Stack variable lookup parses frame descriptors to find variable names and ranges. Allocation/free stack queries find the heap chunk, choose allocation or free stack IDs, read the stack depot, translate PCs to previous-instruction PCs, and copy at most the requested number of frames.

## Dependencies

The file depends on ASan allocator, descriptions, flags, internal state, mapping, reports, thread support, and sanitizer_common stack depot.

## Integration Points

These functions are exported with sanitizer interface attributes for LLDB/GDB helpers, diagnostic tooling, and user debugging code that wants structured information from ASan at runtime.

## Risks

Stack variable names depend on parseable frame descriptors. Heap stack queries return nothing for invalid chunks or missing allocation/free thread IDs. The locate API returns string constants and output buffers, so callers must provide adequate buffer sizes and handle zero region values for shadow or unknown cases.

## Test/Build Signals

Runtime signals include heap/global/stack/shadow addresses being classified correctly, stack variable names and region sizes being filled when descriptors are available, allocation/free traces matching stack depot contents, and shadow scale/offset matching ASan mapping constants.
