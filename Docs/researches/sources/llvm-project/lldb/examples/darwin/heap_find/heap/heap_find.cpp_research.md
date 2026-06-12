# Research: sources/llvm-project/lldb/examples/darwin/heap_find/heap/heap_find.cpp

## Purpose
This C++ file implements a Darwin dynamic library for inspecting active malloc allocations from inside a debugged process. After loading the dylib into an inferior, users can call exported functions from LLDB expressions to locate pointer values, C strings, Objective-C objects, blocks containing an address, heap summary information, and malloc stack history.

## Important APIs/Data Structures
The public expression-facing functions include `find_pointer_in_heap`, `find_pointer_in_memory`, `find_objc_objects_in_memory`, `find_cstring_in_heap`, `find_block_for_address`, `get_heap_info`, and `get_stack_history_for_address`. `malloc_match` is the returned match record, containing the allocation base, allocation size, match offset, and type flags. `malloc_stack_entry` records stack logging results with an address, flags, argument, frame count, and `MAX_FRAMES` frame addresses.

`MatchResults` and `MallocStackLoggingEntries` are fixed-capacity global result buffers that return null-terminated arrays for LLDB consumption. `ObjCClasses` caches and sorts Objective-C class pointers for fast `isa` lookup, while `ObjCClassInfo` aggregates Objective-C instance counts and byte totals. `range_contains_data_callback_info_t` is the shared baton for searches by address, byte pattern, Objective-C class, or heap summary.

## Control Flow
Search functions initialize global result storage, fill a `range_contains_data_callback_info_t`, and call `foreach_zone_in_this_process`. That helper enumerates malloc zones through `malloc_get_all_zones` and each zone's introspection enumerator; if requested, it also scans readable and writable VM regions through `mach_vm_region_recurse`. Each discovered range is sent to `range_info_callback`, which checks containment, byte-pattern matches, Objective-C `isa` matches, or heap-summary classification depending on the baton type.

Stack history retrieval checks `stack_logging_enable_logging`, then either calls `__mach_stack_logging_get_frames` for the current allocation or `__mach_stack_logging_enumerate_records` plus `__mach_stack_logging_frames_for_uniqued_stack` for history. Heap summary mode resets Objective-C class totals, enumerates active ranges, and prints a count- or byte-sorted report.

## Dependencies
The implementation depends on Darwin Mach APIs, malloc introspection, Objective-C runtime APIs, `dlfcn`, and private stack logging symbols. It uses `vm_allocate` in `safe_malloc` to allocate helper buffers without perturbing malloc enumeration. It also depends on being loaded into the same process whose allocations are inspected.

## Integration Points
The companion Makefile builds this source into `libheap.dylib`, and comments document loading it with `process load` in LLDB. LLDB expressions call the exported C-style functions directly and inspect the returned null-terminated arrays. The type flags align with descriptions used by the Python heap command module, though this file prints some summaries directly to the inferior's stdout.

## Risks
The code is Darwin-only and uses private stack logging declarations, so ABI or symbol availability can break it. Global fixed-size buffers cap matches and stack entries, which can silently truncate large searches. The helper reads target memory directly through same-process pointers and scans malloc/VM ranges, so invalid metadata, allocator changes, or concurrent mutation can destabilize results. Objective-C classification assumes the first pointer in a block is an `isa` and can produce false positives or miss nonstandard object layouts.

## Test/Build Signals
The build signal is successful creation of `libheap.dylib` from the local Makefile. Functional tests should load the dylib into a Darwin process and verify `find_pointer_in_heap`, `find_cstring_in_heap`, and `find_block_for_address` return expected `malloc_match` records; stack-history tests require malloc stack logging to be enabled before the target allocates memory.
