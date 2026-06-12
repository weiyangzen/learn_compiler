# Research: sources/linux/drivers/gpu/drm/stm/ltdc.h

## Purpose
`ltdc.h` defines the private LTDC state shared between the STM DRM core driver and the LTDC implementation. It also declares the LTDC load/unload and power-management entry points used by `drv.c`.

## Important APIs/Data Structures
`struct ltdc_caps` describes hardware capabilities: hardware version, layer count, layer offsets/register layouts, bus width, supported pixel formats, pad frequency limit, IRQ count, YCbCr support, shadow registers, CRC, dynamic z-order, rotation, and FIFO threshold support. `struct ltdc_device` stores MMIO/regmap, pixel/LVDS/bus clocks, error-counter lock, caps, IRQ state, FIFO/transfer counters, per-plane FPS counters, suspend atomic state, and CRC bookkeeping. `struct ltdc_plat_data` supplies pad maximum frequency from OF match data.

## Control Flow
`drv.c` allocates `struct ltdc_device` as `drm_device.dev_private`, then `ltdc_load()` fills in clocks, registers, caps, interrupts, CRTC, and planes. Suspend/resume calls in `drv.c` delegate hardware clock handling to `ltdc_suspend()` and `ltdc_resume()`.

## Dependencies
The header assumes DRM types, regmap, clocks, mutexes, and `ktime_t` are visible through including source files. It does not include those headers itself, keeping this as a local private header.

## Integration Points
This header is the contract between `drv.c` and `ltdc.c`. It also defines the in-memory fields consumed by CRTC/plane/IRQ logic in `ltdc.c`.

## Risks
Because the struct is shared privately, changes to fields must be coordinated between the core driver and LTDC implementation. Several booleans encode hardware feature gates; forgetting to initialize one in `ltdc_get_caps()` can silently change runtime behavior.

## Test/Build Signals
Compile-time validation comes from `drv.c` and `ltdc.c` using the same declarations. Runtime validation is indirect: successful LTDC probe, modesets, suspend/resume, and hardware-specific feature operation confirm that `ltdc_caps` and `ltdc_device` fields are initialized consistently.
