# Research: sources/linux/include/linux/spi/mxs-spi.h

## Purpose
This header defines Freescale i.MX23/i.MX28 SSP/SPI register offsets, bit masks, helper macros, runtime state, and clock-rate helper declaration.

## Important APIs/data structures
Register definitions cover `HW_SSP_CTRL0`, command, transfer/block size, timing, control, data, response, and status registers with bitfield masks. `ssp_is_old()` selects i.MX23 versus i.MX28 register layout. `enum mxs_ssp_id` identifies hardware generation. `struct mxs_ssp` stores device, MMIO base, clock, clock rate, device ID, DMA channel/direction, and PIO words. `mxs_ssp_set_clk_rate()` updates SSP clock rate.

## Control flow
Controller code uses the macros to program SSP registers, using `ssp_is_old()` for layout differences. Transfers may use DMA state or PIO words, and clock setup goes through `mxs_ssp_set_clk_rate()`.

## Dependencies
It depends on DMA engine types and expects device, clock, and MMIO types from included kernel context.

## Integration points
The header supports SPI/MMC/SSP controller code on MXS SoCs and integrates with DMAengine and clock frameworks.

## Risks
Register offsets differ between i.MX23 and i.MX28; using the wrong device ID targets wrong registers. Bitfield helper macros must be given already-range-checked values. DMA direction fields must match transfer direction.

## Test/build signals
Build signals include MXS SPI/SSP driver compilation. Runtime signals include correct clock programming, register access on both hardware generations, and successful PIO/DMA transfers.
