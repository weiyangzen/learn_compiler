# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/amdgpu_seq64.h

## Purpose
This header declares the seq64 allocator state and APIs for managing fixed-size 64-bit slots in a shared AMDGPU BO.

## Important APIs/Data Structures
`AMDGPU_MAX_SEQ64_SLOTS` derives the number of slots from the reserved VA size and `sizeof(u64)`. `struct amdgpu_seq64` stores the backing BO, slot count, GPU base address, CPU base pointer, and bitmap of used slots. Declared functions cover init, fini, alloc, free, map, and unmap.

## Control Flow
The header contains declarations only. Runtime flow is implemented by `amdgpu_seq64.c`: initialize a backing BO, map it into VMs, allocate/free slots from the bitmap, and tear it down.

## Dependencies
It includes `amdgpu_vm.h`, which provides VM, device, file-private, and BO VA types required by the prototypes.

## Integration Points
User queue, VM update, and fence-memory code can hold or map seq64 slots via this interface. File-private teardown uses `amdgpu_seq64_unmap` to remove per-VM mappings.

## Risks
The header names the free parameter `gpu_addr`, while the implementation computes from a reserved VA value. This naming mismatch is a maintenance hazard. The bitmap capacity is compile-time tied to reserved VA size; changing the reserved range changes allocator capacity.

## Test/Build Signals
Build signals include users compiling against the struct layout and function prototypes. Runtime validation is indirect through seq64 initialization, per-VM map/unmap, slot allocation exhaustion, and slot reuse after free.
