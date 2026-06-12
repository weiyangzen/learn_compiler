# Research: sources/linux/drivers/gpu/drm/radeon/cik_sdma.c

## Purpose

`cik_sdma.c` implements Radeon CIK System DMA support. It loads SDMA firmware into both SDMA engines, configures and tears down the two gfx SDMA rings, emits SDMA packets for indirect buffers, fences, semaphores, copies, VM page-table updates, HDP flushes, and TLB invalidation, and provides ring/IB tests plus lockup detection.

## Important APIs/Data Structures

- Lifecycle APIs: `cik_sdma_resume()`, `cik_sdma_enable()`, and `cik_sdma_fini()`.
- Ring pointer APIs: `cik_sdma_get_rptr()`, `cik_sdma_get_wptr()`, and `cik_sdma_set_wptr()`.
- Submission/synchronization APIs: `cik_sdma_ring_ib_execute()`, `cik_sdma_fence_ring_emit()`, and `cik_sdma_semaphore_ring_emit()`.
- Memory and VM APIs: `cik_copy_dma()`, `cik_sdma_vm_copy_pages()`, `cik_sdma_vm_write_pages()`, `cik_sdma_vm_set_pages()`, `cik_sdma_vm_pad_ib()`, and `cik_dma_vm_flush()`.
- Diagnostics APIs: `cik_sdma_ring_test()`, `cik_sdma_ib_test()`, and `cik_sdma_is_lockup()`.
- Key state comes from `struct radeon_device`, `struct radeon_ring`, `struct radeon_ib`, `struct radeon_fence`, `struct radeon_sync`, `struct radeon_semaphore`, firmware headers, writeback memory, and ring indices `R600_RING_TYPE_DMA_INDEX` and `CAYMAN_RING_TYPE_DMA1_INDEX`.

## Control Flow

Resume first calls `cik_sdma_load_microcode()`, which halts SDMA, loads either new-format little-endian firmware through `sdma_firmware_header_v1_0` or legacy big-endian firmware of `CIK_SDMA_UCODE_SIZE`, writes the SDMA ucode version, and resets ucode address registers. `cik_sdma_resume()` then unhalts the engines and runs `cik_sdma_gfx_resume()` followed by the placeholder compute/RLC queue resume.

`cik_sdma_gfx_resume()` iterates SDMA0 and SDMA1, programs semaphore timers, ring-buffer size, endian/writeback bits, read/write pointers, writeback addresses, ring base addresses, ring enable, and IB enable. It marks each ring ready and calls `radeon_ring_test()`; failure clears readiness and aborts. Stop/finish paths halt the engines, disable ring/IB control, mark rings not ready, perform an SDMA soft reset, and free both rings.

Packet emission functions write SDMA packet words into Radeon rings or IB buffers. IB execution optionally writes a next-read-pointer marker through writeback memory, pads to the required 8-dword boundary, and emits an indirect-buffer packet with VMID bits. Fences emit an SDMA fence write, trap interrupt, and HDP flush. Copies split transfers into `0x1fffff`-byte chunks. VM updates split large page-table operations to SDMA packet limits, and VM flush switches VMID-specific registers, flushes HDP, invalidates the VM TLB, and polls for completion.

## Dependencies

The file includes Linux firmware support and Radeon headers: `radeon.h`, `radeon_ucode.h`, `radeon_asic.h`, `radeon_trace.h`, `cik.h`, and `cikd.h`. It depends heavily on Radeon ring, fence, sync, IB, VM, TTM, writeback, register-access, and firmware helpers. Packet/register constants such as `SDMA_PACKET`, `SDMA_OPCODE_*`, `SDMA0_*`, `GPU_HDP_FLUSH_*`, `VM_INVALIDATE_REQUEST`, and `SRBM_SOFT_RESET` come from the CIK register headers.

## Integration Points

The SDMA rings integrate with Radeon's copy callback path through `cik_copy_dma()`, with fence handling through `radeon_fence_emit()` and SDMA trap packets, with VM management through the page-table update and flush helpers, and with reset handling through `cik_gpu_check_soft_reset()`. Firmware loading integrates with `rdev->sdma_fw` and `rdev->new_fw`. Memory management integration is visible in active VRAM-size changes when the copy ring is one of the SDMA rings.

## Risks

Compute/RLC SDMA queue stop/resume and teardown are marked `XXX todo`, so this file fully handles gfx SDMA rings but not compute queues. Ring pointers are stored in dwords while hardware registers use byte addresses masked with `0x3fffc`; incorrect conversion would desynchronize software and hardware pointers. IB packets must end on an 8-dword boundary and base addresses must be 32-byte aligned. Firmware format handling is split between new and legacy formats, so blob/header mismatches fail bring-up. The stop path uses a broad SDMA soft reset because clean shutdown was unreliable, which is intentionally heavy-handed. VM page update helpers append directly to IB buffers and rely on callers to reserve enough dwords.

## Test/Build Signals

Build success requires firmware header types, Radeon ring/fence/sync/VM helpers, CIK register macros, and DMA reservation types to be available. Runtime self-tests are explicit: `cik_sdma_ring_test()` writes `0xDEADBEEF` to writeback memory through the ring and polls for it, while `cik_sdma_ib_test()` schedules an IB, waits on its fence, and checks the same writeback pattern. Additional signals include firmware header printouts, `DRM_ERROR` messages for ring lock/schedule/fence failures, timeout returns from ring or IB tests, and lockup reports from `cik_sdma_is_lockup()`.
