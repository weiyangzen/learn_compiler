# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/amdgpu_ring_mux.c

## Purpose
This file implements the GFX software-ring multiplexer that copies command packets from multiple software rings into one real hardware ring. It also supports mid-command-buffer preemption handling and resubmission of low-priority work after a trailing fence indicates preemption.

## Important APIs/Data Structures
Key APIs are `amdgpu_ring_mux_init`, `amdgpu_ring_mux_fini`, `amdgpu_ring_mux_add_sw_ring`, `amdgpu_ring_mux_set_wptr`, `amdgpu_ring_mux_get_wptr`, `amdgpu_ring_mux_get_rptr`, software-ring wrappers, IB start/end/offset marking, and `amdgpu_mcbp_handle_trailing_fence_irq`. Important state lives in `struct amdgpu_ring_mux`, `struct amdgpu_mux_entry`, and `struct amdgpu_mux_chunk`; chunks are allocated from `amdgpu_mux_chunk_slab`.

## Control Flow
Initialization allocates mux entries, creates a chunk slab, initializes the spinlock, and sets up a resubmit timer. Adding a software ring assigns an entry index and initializes its chunk list. Setting a software ring write pointer locks the mux, optionally processes pending resubmits for low-priority rings, computes copy ranges, copies dwords from software ring to real ring with wrap handling, and commits the real ring. IB begin allocates a chunk with start and offset placeholders; IB end records end and sync sequence, then removes chunks whose fences have signaled. MCBP scans for long-unsignaled low-priority fences while high-priority work is pending, triggers real-ring preemption, and later resubmits affected chunks.

## Dependencies
The file depends on `amdgpu_ring_mux.h`, `amdgpu_ring.h`, AMDGPU core GFX muxer state, DMA fence helpers, ring patch callbacks, timers, spinlocks, slab caches, and DRM logging.

## Integration Points
Generic ring hooks in `amdgpu_ring.c` call software-ring begin/end/mark functions when `ring->is_sw_ring` is set. GFX code owns `adev->gfx.muxer` and MCBP flags. Fence tracking, ring preemption, and ring patch callbacks allow preempted low-priority command buffers to be repaired and resubmitted.

## Risks
The global `amdgpu_mux_chunk_slab` is shared and created/destroyed by mux init/fini, so multiple mux lifetimes would need care. `list_last_entry` is used after list setup and assumes an active chunk exists. Resubmit timing relies on fence sequence comparisons and CPU-visible fence memory. Copying from software to real rings must reserve the exact wraparound dword count. Some paths log and return without failing callers, which can hide mux entry setup mistakes.

## Test/Build Signals
Runtime signals include correct low/high software ring names and priorities, real ring write-pointer movement after software submissions, MCBP preemption and trailing-fence IRQ handling, resubmit timer execution, and absence of stale chunks after fence completion. Build signals require ring patch/preempt callbacks for software-ring-capable GFX rings.
