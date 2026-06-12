# Research: sources/linux/drivers/media/platform/ti/vpe/sc.h

## Purpose
`sc.h` defines the TI VPE/VIP scaler register map, coefficient-memory geometry, state container, and public helper prototypes.

## Important APIs/Data Structures
The register macros define offsets `CFG_SC0` through `CFG_SC25` and bitfields for bypass, linear scaling, decimation, RAV, interlace flags, target/source dimensions, accumulators, thresholds, high-pass filter coefficients, trim/original offsets, and related scaler controls. Geometry constants define 32 phases, seven horizontal taps, five vertical taps, eight memory-aligned tap slots, maximum 2047-pixel dimensions, and `SC_COEF_SRAM_SIZE`. `struct sc_data` stores MMIO resource data, loaded coefficient DMA addresses, coefficient reload flags, and the platform device.

## Control Flow
The header has no executable control flow. It provides the constants used by `sc.c` to fill shadow registers and copy coefficients in the memory layout expected by the scaler hardware.

## Dependencies
The header relies on kernel fixed-width types, `dma_addr_t`, `bool`, MMIO annotations, `struct resource`, and `struct platform_device` supplied by includers. It is designed to be paired with `sc.c` and the coefficient tables in `sc_coeff.h`.

## Integration Points
VPE/VIP callers include this header to create a scaler helper, configure scaling registers, load coefficients, and interpret debug dumps. `SC_COEF_SRAM_SIZE` and tap/phase constants define the memory buffer size expected when loading coefficient SRAM.

## Risks
Register masks and shifts must match hardware; bad definitions can silently program wrong dimensions or accumulator values. Maximum dimension constants need to match caller validation. Coefficient-memory alignment is shared with `sc.c`; changing tap constants without updating table dimensions or copy loops would corrupt coefficient payloads.

## Test/Build Signals
Compilation of `sc.c` and VPE/VIP consumers validates the macro/type contract. Runtime signals include correct register dumps, successful coefficient-memory loads of `SC_COEF_SRAM_SIZE`, and expected scaler behavior for bypass, upscaling, downscaling, and RAV cases.
