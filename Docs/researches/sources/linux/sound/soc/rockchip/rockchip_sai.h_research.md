# Research: sources/linux/sound/soc/rockchip/rockchip_sai.h

## Purpose
This header defines the Rockchip SAI register map and bitfield macros used by `rockchip_sai.c`. It is the hardware contract for configuring transfer control, frame sync, mono operation, clocking, DMA thresholds, interrupts, lane routing, FIFO status, version detection, and frame-sync timeout handling.

## Important APIs/data structures
There are no C functions or structures. The important API is the macro set: `SAI_XCR_*` for TX/RX control fields, `SAI_FSCR_*` for frame sync width and pulse width, `SAI_XFER_*` for clock/frame/stream start bits and idle status, `SAI_CKR_*` for master/slave clock polarity and divider, `SAI_DMACR_*` for DMA enable and FIFO levels, `SAI_INTCR_*`/`SAI_INTSR_*` for interrupt control/status, `SAI_RX_PATH*`/`SAI_TX_PATH*` for lane routing, and `SAI_VER_*` for hardware feature gates.

## Control flow
The header has no runtime flow. Its macros are consumed during probe, format setup, hardware parameter setup, runtime PM, interrupt handling, path configuration, and controls in `rockchip_sai.c`.

## Dependencies
The file expects kernel bit helpers such as `BIT()` and `GENMASK()` to be available through including C files. It is tightly coupled to the SAI register layout and to the regmap access policy in the C driver.

## Integration points
`rockchip_sai.c` includes this header directly. The register offsets define the MMIO addresses used by regmap. Version constants gate features such as status register interpretation and frame sync error/lost detection.

## Risks
Many macros encode hardware values as `x - 1`, so callers must pass validated nonzero widths, divider values, lanes, and slot counts. The header includes a visible `TODO` comment on `SAI_CLR_FCR`, indicating uncertainty about one clear bit. Typos or incorrect bit positions here would propagate to every runtime path because there is no type checking around macro composition.

## Test/build signals
Build signals are successful compilation of `rockchip_sai.c` and no undefined bit helper macros. Runtime validation comes indirectly from correct stream start/stop, frame-width programming, DMA thresholds, path routing controls, and interrupt clear behavior on actual SAI hardware.
