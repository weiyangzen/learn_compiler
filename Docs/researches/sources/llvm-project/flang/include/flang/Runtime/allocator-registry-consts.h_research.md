# Research: sources/llvm-project/flang/include/flang/Runtime/allocator-registry-consts.h

## Purpose
Defines numeric allocator registry positions used by the Flang runtime, including the default allocator and CUDA Fortran-related allocator slots.

## Important APIs/Data Structures
- `kDefaultAllocator = 0`.
- CUF allocator positions: `kPinnedAllocatorPos`, `kDeviceAllocatorPos`, `kManagedAllocatorPos`, and `kUnifiedAllocatorPos`.
- Constants are wrapped by `RT_OFFLOAD_VAR_GROUP_BEGIN`/`RT_OFFLOAD_VAR_GROUP_END`, making them available in offload-aware builds.

## Control Flow
There is no executable control flow. The constants are compile-time selectors used by code that records or decodes allocator indices.

## Dependencies
This header relies on the offload variable group macros being defined before inclusion, likely through common runtime API attribute infrastructure included elsewhere by consumers.

## Integration Points
Allocator indices integrate with descriptor allocation metadata, especially the allocator index bits defined in `descriptor-consts.h`. Runtime allocation routines for allocatables and pointers can use these constants to identify default, pinned, device, managed, or unified allocation behavior.

## Risks
The numeric values are ABI-significant. Changing positions can break encoded descriptor allocator metadata or mismatch compiler-generated code. The header does not include the macro definitions for the offload groups, so consumers must include it in a build context where those macros are available.

## Test/Build Signals
Build validation is primarily compile-time: consumers should include the header in host and offload builds without missing macro errors. Runtime signals come from allocation tests that request non-default allocators and confirm descriptor allocator indices decode consistently.
