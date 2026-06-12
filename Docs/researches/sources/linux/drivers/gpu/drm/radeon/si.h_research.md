# Research: sources/linux/drivers/gpu/drm/radeon/si.h

## Purpose

`si.h` is the small private interface header for the Radeon Southern Islands implementation. It forward-declares the core Radeon structures needed by SI helpers and exposes a limited set of SI-specific routines to other Radeon driver files without exposing the large implementation details in `si.c`.

## Important APIs and Data Structures

- `struct radeon_device` is forward-declared as the main per-GPU driver state object passed to all exported SI helpers.
- `struct radeon_mc` is forward-declared for memory-controller placement helpers.
- `si_mc_load_microcode(struct radeon_device *rdev)` loads SI memory-controller firmware into hardware.
- `si_gpu_check_soft_reset(struct radeon_device *rdev)` returns a reset mask describing which SI hardware blocks appear busy or hung.
- `si_vram_gtt_location(struct radeon_device *rdev, struct radeon_mc *mc)` computes VRAM and GTT placement for SI memory controller state.
- `si_rlc_reset(struct radeon_device *rdev)` performs an RLC soft reset.
- `si_init_uvd_internal_cg(struct radeon_device *rdev)` initializes UVD internal clock-gating state.
- `si_get_csb_size(struct radeon_device *rdev)` and `si_get_csb_buffer(struct radeon_device *rdev, volatile u32 *buffer)` size and build the RLC clear-state buffer.

## Control Flow

- The header has no executable control flow. Its include guard `__SI_H__` prevents duplicate declarations.
- Callers include this header when they need SI helpers implemented in `si.c`, including paths that need MC firmware loading, reset-status queries, RLC reset/clear-state support, UVD clock-gating setup, or memory placement.
- The forward declarations avoid requiring this header to include the full Radeon device and memory-controller definitions.

## Dependencies

- This header depends on a visible `u32` typedef from the including translation unit or previously included kernel/Radeon headers.
- It intentionally avoids including the full Radeon headers itself; it only names `struct radeon_device` and `struct radeon_mc`.
- The implementations are provided by `si.c`. In this work item, `si_dma.c` includes this header to call `si_gpu_check_soft_reset`.

## Integration Points

- Reset and lockup code in other SI-related files can use `si_gpu_check_soft_reset` and `si_rlc_reset` without duplicating register-status logic.
- Memory initialization code can use `si_mc_load_microcode` and `si_vram_gtt_location` as the SI-specific backend.
- RLC power-management setup can request clear-state buffer sizing and contents through `si_get_csb_size` and `si_get_csb_buffer`.
- UVD setup can call `si_init_uvd_internal_cg` when media block clock gating needs SI-specific register programming.

## Risks

- Because the header declares only a narrow API, any signature drift between this file and `si.c` breaks compilation immediately.
- The header relies on external inclusion order for `u32`; moving it into a different include context without the usual Radeon/kernel typedefs could fail.
- Exposed helpers operate on hardware registers and shared `rdev` state, so misuse by callers at the wrong lifecycle phase can be unsafe even though the prototypes are simple.
- The clear-state buffer API uses `volatile u32 *`, reflecting hardware-facing memory. Callers must provide a correctly sized, correctly mapped buffer based on `si_get_csb_size`.

## Test and Build Signals

- Build coverage should confirm every declaration matches exactly one implementation in the SI Radeon code and that consumers include the header with the needed typedef context.
- Link coverage should catch missing implementations for all declared functions.
- Runtime signals come from the implementations: successful MC firmware load, reset-status detection, RLC clear-state generation, and UVD clock-gating initialization.
- No standalone unit tests are implied by this header; it is validated through compile/link checks and the runtime paths that call the declared functions.
