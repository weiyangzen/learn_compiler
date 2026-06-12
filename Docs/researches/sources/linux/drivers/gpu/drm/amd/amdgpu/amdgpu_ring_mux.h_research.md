# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/amdgpu_ring_mux.h

## Purpose
This header declares the AMDGPU software-ring multiplexer interface and data structures used to multiplex multiple software GFX rings onto one hardware ring.

## Important APIs/Data Structures
`struct amdgpu_mux_entry` records each software ring's copied range and software read/copy/write pointers. `enum amdgpu_ring_mux_offset_type` identifies control, DE, and CE patch locations. `enum ib_complete_status` defines default, preempted, and completed IB states. `struct amdgpu_ring_mux` owns the real ring, entry array, lock, resubmit state, timer, and trailing-fence flag. `struct amdgpu_mux_chunk` records one IB chunk's software-ring range, fence sequence, and patch offsets.

## Control Flow
The header declares lifecycle functions, software-ring registration, wptr/rptr accessors, IB chunk start/end/offset marking, trailing-fence handling, and software-ring function-table wrappers for GFX. The concrete implementation copies software-ring ranges to the hardware ring and uses chunk metadata during preemption resubmission.

## Dependencies
It includes Linux timer and spinlock headers and `amdgpu_ring.h`. It forward-declares `struct amdgpu_ring` but still relies on ring fields through the implementation.

## Integration Points
GFX ring setup uses this ABI for software rings. Generic ring hooks call `amdgpu_sw_ring_ib_begin`, `amdgpu_sw_ring_ib_end`, and `amdgpu_sw_ring_ib_mark_offset`. Hardware interrupt handling can call `amdgpu_mcbp_handle_trailing_fence_irq` after trailing fence updates.

## Risks
The data structures assume a bounded number of software rings known at mux initialization. Patch offsets use `buf_mask + 1` as an invalid sentinel, so comparisons must use the same convention. Resubmit state couples low-priority ring chunk lists with real-ring preemption progress.

## Test/Build Signals
Build signals include GFX code compiling against the mux APIs and software-ring callbacks. Runtime signals include software ring rptr/wptr debug visibility, correct low/high priority mapping, and successful MCBP resubmission after preemption.
