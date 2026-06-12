# Research: sources/llvm-project/compiler-rt/lib/hwasan/hwasan_allocator.h

## Purpose
This header defines HWASan allocator metadata, allocator type configuration, chunk-view helpers, heap allocation history records, and allocator lifecycle declarations.

## Important APIs/Data Structures
`Metadata` stores allocation stack/thread context, requested size split across low/high fields, chunk state, and LSan tag in 16 bytes. `HwasanMapUnmapCallback` updates memory usage and clears tags before unmapping. `AP64` configures `SizeClassAllocator64`, space size, metadata size, and size-class map. `HwasanChunkView` exposes allocation state and bounds. `HeapAllocationRecord` feeds use-after-free reports.

## Control Flow
The header only declares behavior and inline metadata methods implemented in the allocator source. Allocator thread lifecycle functions initialize and destroy per-thread caches.

## Dependencies
It includes core HWASan definitions, internal ABI declarations, mapping, poisoning, LSan common headers, sanitizer allocator interfaces, allocator reports, and ring buffers. It requires AArch64, x86_64, or RISC-V.

## Integration Points
The allocator implementation, report generator, LSan adapter, and runtime initialization all depend on these declarations. `HwasanChunkView` is the safe report-time abstraction over raw allocator metadata.

## Risks
The `Metadata` size is asserted at 16 bytes and is part of allocator layout. Changing `AP64` space constants affects address-space reservations and aliasing mode. `HeapAllocationRecord` size and fields affect per-thread report history memory.

## Test/Build Signals
Build success validates platform gating and allocator type composition. Runtime reports for heap chunks, UAF history, and LSan leak scans indirectly validate metadata and chunk-view behavior.
