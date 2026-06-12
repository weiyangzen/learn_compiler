# Research: sources/linux/sound/soc/rockchip/rockchip_i2s.h

## Purpose
This header defines register offsets, bit masks, and field helper macros for the Rockchip I2S controller used by `rockchip_i2s.c` and included by several Rockchip machine drivers.

## Important APIs/Data Structures
The header provides macros for TX/RX control fields (`I2S_TXCR_*`, `I2S_RXCR_*`), clock control (`I2S_CKR_*`), FIFO levels, DMA control, interrupt status/control, transfer start/stop, clear bits, FIFO data registers, channel encodings, IO direction encodings, and MMIO register offsets.

## Control Flow
There is no executable control flow. The macros are consumed by controller code to compose values for `regmap_update_bits()` and by machine code that needs shared register/channel definitions.

## Dependencies
The header depends on Linux bit macros being available from includers. Its constants are tied to the Rockchip I2S hardware register layout and the GRF IO direction encodings used by supported SoCs.

## Integration Points
`rockchip_i2s.c` uses this header for every register access. Machine drivers include it mostly for shared controller definitions while building DAI links against the Rockchip I2S driver.

## Risks
Field macros often encode hardware values as `x - 1` or shifted channel enums, so callers must pass hardware-valid nonzero widths/dividers. Incorrect IO direction constants can swap available playback/capture lanes. Because this is a shared header, any macro rename or semantic change affects controller and machine drivers together.

## Test/Build Signals
Build success of `rockchip_i2s.c` and machine drivers is the primary signal. Runtime validation is indirect: correct audio format, divider, DMA threshold, and channel behavior indicate these register definitions match hardware.
