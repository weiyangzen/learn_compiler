# Research: sources/llvm-project/compiler-rt/lib/asan/asan_descriptions.cpp

## Purpose

`asan_descriptions.cpp` implements address classification and human-readable explanations for ASan reports, covering shadow memory, heap chunks, stack frames, globals, thread ancestry, and wild addresses.

## Important APIs/Data Structures

Implemented APIs include `DescribeThread()`, `DescribeAddressIfShadow()`, `GetShadowAddressInformation()`, `GetHeapAddressInformation()`, `DescribeAddressIfHeap()`, `GetStackAddressInformation()`, `DescribeAddressIfStack()`, `GetGlobalAddressInformation()`, `DescribeAddressIfGlobal()`, description `Print()` methods, `AddressDescription` construction, and `PrintAddressDescription()`.

## Control Flow

Thread descriptions walk creator ancestry when requested. Shadow classification checks low shadow, high shadow, and shadow gap. Heap classification finds the nearest ASan chunk, computes whether the bad address is left, right, or inside the user region, and retrieves allocation/free stack IDs. Stack classification locates the owning ASan thread and parses frame access metadata. Global classification asks the global registry for nearby globals. `AddressDescription` checks shadow first, then heap/stack/global, with AIX checking globals before heap/stack as a platform workaround.

## Dependencies

The file depends on ASan allocator chunk views, mapping helpers, report/global helpers, stack parsing, thread registry, flags, stack depot, and sanitizer common formatted output.

## Integration Points

ASan error printers call these routines to explain invalid addresses after the primary stack trace. Debugging APIs reuse the same classification through `AddressDescription`.

## Risks

Address classification can race with thread or heap state unless callers lock appropriately. Stack frame descriptors may be missing or unparsable. AIX has special ordering because some shared-library globals can appear in a stack region. Global lookup is bounded to a small fixed number of nearby globals.

## Test/Build Signals

Runtime signals include reports naming heap allocation/free sites, stack variables and offsets, global names/locations, shadow area names, thread creation stacks, and wild pointer fallback text. Platform tests should cover the AIX global-order workaround and PowerPC/AIX function descriptor frame-PC adjustment.
