# Research: sources/llvm-project/compiler-rt/lib/xray/xray_segmented_array.h

## Purpose
Defines __xray::Array, a non-shrinking segmented container used by XRay runtime code that needs append-heavy storage with allocator-owned segment lifetime.

## Important APIs/Data Structures
- Includes/imports: "sanitizer_common/sanitizer_allocator.h", "xray_allocator.h", "xray_utils.h", <cassert>, <type_traits>, <utility>
- Primary declarations/symbols: T, Array, Segment, U, Iterator, V, W, V, W, Predicate (14 total)
- __xray::Array<T> exposes append-only vector-like operations: AppendEmplace, Append, trim, begin/end, front/back, operator[], size, empty, and find_element.
- The nested Segment list uses Prev/Next links plus inline Data storage; Allocator<SegmentSize> owns the memory blocks.

## Control Flow
- Control flow is defined by declarations and helper routines in this file and by callers elsewhere in compiler-rt.
- Append operations lazily allocate the first segment, append new segments at capacity boundaries, and construct elements in-place.
- trim() decreases logical size and splices unused tail segments onto a freelist for later reuse.
- Iterators track segment pointer, global offset, and size to move across segment boundaries.

## Dependencies
- Direct includes/imports: "sanitizer_common/sanitizer_allocator.h", "xray_allocator.h", "xray_utils.h", <cassert>, <type_traits>, <utility>
- Depends on XRay runtime globals, sanitizer_common support, target ABI conventions, and compiler-emitted sled layouts.
- Assembly files are target-specific and integrate with builtins/sanitizer assembly macro headers where included.

## Integration Points
- Integrated into compiler-rt XRay runtime builds for supported targets.
- Called from compiler-inserted instrumentation sleds or from XRay runtime components that manage logging, timing, or patching.

## Risks
- Segment size and alignment calculations must stay compatible with the allocator and the element type.
- Iterator movement and trim/free-list splicing rely on sentinel invariants; off-by-one errors can corrupt traversal.
- Destructors run for live elements but storage ownership remains with the allocator, so lifetime assumptions are non-standard.

## Test/Build Signals
- Build signal is compiler-rt XRay runtime compilation on target configurations that include this architecture or utility.
