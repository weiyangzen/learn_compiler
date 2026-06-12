# Research: sources/linux/drivers/media/platform/microchip/microchip-isc-regs.h

## Purpose
This header centralizes register offsets, bit fields, masks, and SoC-specific offset deltas for the Microchip ISC/XISC hardware blocks.

## Important APIs/data structures
Definitions cover control, PFE, clock, interrupt, DPC, white balance, CFA, color correction, gamma, scaler, CSC, CBC/CBHS, subsampling, RLP, histogram, DMA, version, and histogram-entry registers. It also defines Bayer layout constants, DMA input modes, RLP pack modes, and SAMA5D2/SAMA7G5 offset constants.

## Control flow
There is no executable flow. The constants are consumed by the common base, clock driver, scaler, and SoC front ends to program the capture pipeline, clock tree, DMA, histogram, and format conversion stages.

## Dependencies
The header depends on `linux/bitops.h` for `BIT` and `GENMASK`. It is tightly coupled to the register layout expected by Microchip ISC and XISC variants.

## Integration points
`struct isc_reg_offsets` in the shared header selects the appropriate offset deltas for each SoC. Product files assign those offsets, while common code combines base register definitions with offsets when programming shared logic.

## Risks
Small mistakes in masks or offset deltas can silently corrupt hardware programming across multiple modules. Similar names such as `ISC_PFE_CFG0_BPS_EIGHT` and `ISC_PFG_CFG0_BPS_TEN` are easy to misuse. Shared definitions for SAMA5D2 and SAMA7G5 require careful offset application in common code.

## Test/build signals
Compile-time validation comes from all files that include this header. Runtime signals include correct version reads, clock status transitions, DMA interrupts, histogram completion, and expected pixel formats for each SoC-specific offset set.
