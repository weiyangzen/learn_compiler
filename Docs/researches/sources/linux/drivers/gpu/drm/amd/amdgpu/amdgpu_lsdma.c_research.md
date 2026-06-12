# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/amdgpu_lsdma.c

## Purpose
`amdgpu_lsdma.c` provides small common wrappers for LSDMA memory operations. It implements register polling and splits large copy/fill requests into hardware-supported chunks before delegating to ASIC-specific LSDMA callbacks.

## Important APIs/Data Structures
- `AMDGPU_LSDMA_MAX_SIZE` caps each hardware copy/fill chunk at `0x2000000` bytes.
- `amdgpu_lsdma_wait_for()` polls a register until `(value & mask) == reg_val` or `adev->usec_timeout` expires.
- `amdgpu_lsdma_copy_mem()` validates nonzero size and calls `adev->lsdma.funcs->copy_mem()` repeatedly.
- `amdgpu_lsdma_fill_mem()` validates nonzero size and calls `adev->lsdma.funcs->fill_mem()` repeatedly.

## Control Flow
The wait helper loops once per microsecond up to the device timeout, reading the target register and returning success when masked bits match. Copy and fill helpers reject zero-length operations, then run a while loop that chooses `min(remaining, AMDGPU_LSDMA_MAX_SIZE)`, invokes the backend callback, advances addresses and remaining size, and aborts on the first backend error.

## Dependencies
The file depends on `amdgpu.h` for device state, register access, timeout, and delay helpers, and `amdgpu_lsdma.h` for the LSDMA function table. Actual hardware programming is supplied by ASIC-specific callbacks.

## Integration Points
Higher-level memory movement or initialization paths can use these wrappers without knowing per-generation LSDMA packet limits. The wrappers sit between generic AMDGPU code and the LSDMA backend in `adev->lsdma.funcs`.

## Risks
The wrappers do not check whether `adev->lsdma.funcs`, `copy_mem`, or `fill_mem` are non-null. Copy/fill chunking assumes the backend operation is synchronous or internally ordered enough for immediate address advancement. `amdgpu_lsdma_wait_for()` returns `-ETIME`, not `-ETIMEDOUT`, which callers must handle. Very large operations are serialized without progress reporting.

## Test/Build Signals
Builds should catch callback signature drift. Runtime tests should cover zero-sized requests, exact chunk-size transfers, multi-chunk transfers, backend error propagation, register polling success, and timeout behavior.
