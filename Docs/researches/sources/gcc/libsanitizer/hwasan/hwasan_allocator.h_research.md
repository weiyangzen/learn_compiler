# Research: sources/gcc/libsanitizer/hwasan/hwasan_allocator.h

## Purpose
This header defines the allocator-side data structures and type aliases used by the HWASan heap runtime. It describes chunk metadata, map/unmap behavior, allocator configuration, heap history records, and the view object used by diagnostics and leak analysis.

## Important APIs/Data Structures
The main structures are `Metadata`, `HwasanMapUnmapCallback`, `AP64`, `HwasanChunkView`, and `HeapAllocationRecord`. Type aliases connect these definitions to sanitizer_common primitives: `PrimaryAllocator`, `Allocator`, `AllocatorCache`, and `HeapAllocationsRingBuffer`. The header also declares `AllocatorThreadStart`, `AllocatorThreadFinish`, `FindHeapChunkByAddress`, and `GetAllocatorStats`.

## Control Flow
Most logic here is declarative rather than executable. `Metadata` stores requested size, allocation context, chunk state, and leak-sanitizer tag. `HwasanMapUnmapCallback` ensures mapped heap regions are shadow-tagged with zero and unmapped ranges are retagged/cleared appropriately. `AP64` configures allocator address-space layout, metadata size, and callback type, while `HwasanChunkView` exposes a read-only interface over an allocated chunk for reports and heap scans.

## Dependencies
It depends on `hwasan.h`, `hwasan_interface_internal.h`, `hwasan_mapping.h`, `hwasan_poisoning.h`, LSan declarations, and several `sanitizer_common` allocator headers.

## Integration Points
The implementation in `hwasan_allocator.cpp` fills in the methods and uses these types as the canonical allocator ABI. Diagnostic/reporting code can use `HwasanChunkView`, while LSan consumes `Metadata` layout and the leak-tag field.

## Risks
This header is layout-sensitive. `Metadata` must stay compatible with the implementation’s atomic loads/stores and with any external consumers expecting allocator metadata shape. `AP64` constants also encode nontrivial address-space assumptions, especially in aliasing mode.

## Test/Build Signals
The architecture/aliasing-specific `AP64::kSpaceBeg` and `kSpaceSize`, the callback hooks, and the declared `HeapAllocationsRingBuffer` are the main signals. If allocator builds break, this header is one of the first places mismatched sanitizer_common APIs will surface.
