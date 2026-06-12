# Research: sources/linux/drivers/gpu/drm/etnaviv/etnaviv_flop_reset.h

## Purpose
This header declares the PPU flop-reset workaround interface used by Etnaviv GPU initialization and teardown paths.

## Important APIs/Data Structures
The declared APIs are `etnaviv_flop_reset_ppu_require`, `etnaviv_flop_reset_ppu_init`, and `etnaviv_flop_reset_ppu_run`. It forward-declares `struct etnaviv_chip_identity`, `struct etnaviv_drm_private`, and `struct etnaviv_gpu`.

## Control Flow
The header itself has no executable flow. Consumers first test chip identity, initialize persistent payload data in driver-private state, and later emit the reset sequence into the GPU ring for a specific GPU.

## Dependencies
It depends only on Linux integer types and the corresponding implementation file for behavior.

## Integration Points
`etnaviv_buffer.c` includes this header to call `etnaviv_flop_reset_ppu_require` and `etnaviv_flop_reset_ppu_run`. Driver setup code can use the init declaration to allocate payload state.

## Risks
The interface does not encode initialization state; callers must ensure `etnaviv_flop_reset_ppu_init` succeeded before `run`, or the implementation will skip with an error. Forward declarations keep dependencies light but hide ownership details.

## Test/Build Signals
Build signals are successful inclusion by buffer and driver code. Runtime signals are indirect through the implementation: requirement checks, payload init success, and safe skipped execution when data is missing.
