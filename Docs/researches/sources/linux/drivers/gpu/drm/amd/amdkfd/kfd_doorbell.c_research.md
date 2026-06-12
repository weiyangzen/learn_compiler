# Research: sources/linux/drivers/gpu/drm/amd/amdkfd/kfd_doorbell.c

## Purpose

This file manages KFD doorbells, the MMIO write locations used by user and kernel queues to notify hardware of write-pointer updates. It allocates kernel doorbells, maps per-process doorbell slices to userspace, reserves process doorbell ranges, and tracks dynamic doorbell IDs with bitmaps.

## Important APIs/Data Structures

- `kfd_doorbell_process_slice` computes how many doorbell bytes a process receives, using KFD queue limits or MES-provided sizing.
- `kfd_doorbell_init` and `kfd_doorbell_fini` allocate and release the kernel doorbell page and kernel doorbell bitmap.
- `kfd_doorbell_mmap` maps one process/device doorbell slice into a process VMA.
- `kfd_get_kernel_doorbell`, `kfd_release_kernel_doorbell`, `write_kernel_doorbell`, and `write_kernel_doorbell64` support kernel queues and ring tests.
- `kfd_alloc_process_doorbells`, `kfd_get_process_doorbells`, and `kfd_free_process_doorbells` manage per-process doorbell backing BOs and bitmaps.

## Control Flow

- Device initialization calls `kfd_doorbell_init`, which creates a bitmap for the reserved kernel page and allocates an amdgpu doorbell-domain BO.
- When userspace maps doorbells, `kfd_doorbell_mmap` validates that the VMA size equals the process slice, obtains or allocates process doorbells, marks the VMA as IO/PFNMAP/noncopyable, sets noncached protection, and remaps the physical BAR range.
- Process doorbell allocation creates a bitmap, marks SOC15 non-CP doorbell ranges and mirrored offsets as unavailable, then allocates a doorbell-domain BO sized for the process slice.
- DQM queue creation later allocates individual doorbell IDs from the QPD bitmap and converts them to BAR offsets.
- Kernel doorbell allocation finds a free slot in the kernel bitmap, maps it to an amdgpu doorbell BAR index, and returns an `__iomem` pointer for writes.

## Dependencies

- Uses KFD process, process-device, QPD, and node structures from `kfd_priv.h`.
- Depends on amdgpu BO helpers, doorbell index translation, doorbell BAR base information, and MES slice sizing.
- Uses Linux bitmap, mutex, VMA flag, page protection, IO remap, and MM helpers.

## Integration Points

- `kfd_device.c` initializes and tears down device-level doorbell state.
- `kfd_device_queue_manager.c` allocates and frees individual queue doorbell IDs from QPD bitmaps and stores BAR offsets in queue properties.
- `/dev/kfd` mmap handling routes doorbell mmap offsets to `kfd_doorbell_mmap`.
- Kernel queues use the kernel doorbell page through `kfd_get_kernel_doorbell` and the write helpers.

## Risks

- `kfd_get_kernel_doorbell` sets the bitmap bit before checking the maximum queue-process limit; if the found index is too high, the function returns `NULL` after consuming a bitmap bit.
- Doorbell mapping requires exact VMA size. Userspace ABI or MES slice-size changes must stay synchronized with mmap expectations.
- SOC15 reserved non-CP and mirrored doorbell ranges must match hardware resource ownership or queues can collide with SDMA, IH, or VCN doorbells.
- Doorbell offsets depend on `device_info.doorbell_size`; mixing 4-byte and 8-byte assumptions can misalign writes.
- User mappings are noncached MMIO; wrong VMA flags or page protections can cause coherency or fork/core-dump hazards.

## Test/Build Signals

- Build signal: amdgpu doorbell-domain BO creation and `amdgpu_doorbell_index_on_bar` must be available.
- Runtime signal: first queue creation per process should allocate a process doorbell BO, and mmap should succeed only for the exact slice size.
- Queue tests should verify CP, SDMA, mirrored SDMA, and MES doorbell offsets are unique and valid.
- Kernel queue tests should allocate, write, release, and reallocate kernel doorbell slots without leaking bitmap entries.
