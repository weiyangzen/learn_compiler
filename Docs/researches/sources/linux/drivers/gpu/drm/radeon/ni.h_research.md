# Research: sources/linux/drivers/gpu/drm/radeon/ni.h

## Purpose

`ni.h` is the small private Northern Islands header that exposes a few Cayman/NI helpers across Radeon driver source files. It avoids exposing the large implementation details from `ni.c` while making interrupt setup, VM fault decoding, and reset-mask detection available to companion modules.

## Important APIs/Data Structures

- Forward declares `struct radeon_device`.
- `cayman_cp_int_cntl_setup(struct radeon_device *rdev, int ring, u32 cp_int_cntl)` programs CP interrupt control for a selected ring.
- `cayman_vm_decode_fault(struct radeon_device *rdev, u32 status, u32 addr)` formats VM protection fault status/address into readable diagnostics.
- `cayman_gpu_check_soft_reset(struct radeon_device *rdev)` returns a `RADEON_RESET_*` bitmask describing currently busy or hung hardware blocks.
- The header has no owned data structures beyond the forward declaration and include guard.

## Control Flow

This header contributes no runtime control flow. It allows implementation files to call functions defined in `ni.c` without including that full implementation. `ni_dma.c` includes it so DMA lockup detection can query the shared reset mask.

## Dependencies

The prototypes require `u32` to be defined before or through surrounding Radeon include order. The concrete implementations depend on register macros and `struct radeon_device` fields from the Radeon DRM driver.

## Integration Points

- Included by `ni.c` for self-consistency.
- Included by `ni_dma.c` to access `cayman_gpu_check_soft_reset()`.
- Can be used by interrupt or VM code that needs `cayman_cp_int_cntl_setup()` or `cayman_vm_decode_fault()` through ASIC callbacks.

## Risks

- Because the header is intentionally minimal, missing prototypes for other exported `ni.c` functions must be provided elsewhere; inconsistent declarations would surface as build errors.
- The header relies on external include order for fixed-width integer typedefs, which is typical in this driver but fragile if reused in isolation.
- Any signature change here must match ASIC callback wiring and implementations exactly.

## Test/Build Signals

- A clean build confirms that users of the three declared functions agree on signatures.
- Runtime signals are indirect: DMA lockup checks use the reset-mask helper, VM faults use the decoder, and CP interrupt programming depends on the interrupt setup helper.
