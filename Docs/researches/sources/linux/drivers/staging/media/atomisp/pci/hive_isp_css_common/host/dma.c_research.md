# Research: sources/linux/drivers/staging/media/atomisp/pci/hive_isp_css_common/host/dma.c

## Purpose
This host implementation file provides the C-side operations for the AtomISP CSS DMA engine block, using the public/local/private headers to validate IDs and access hardware registers.

## Important APIs/data structures
functions `dma_set_max_burst_size`

## Control flow
`dma_set_max_burst_size()` validates the DMA ID and nonzero burst size, subtracts one for the hardware encoding, and stores it in the per-connection device-info register computed by `DMA_DEV_INFO_REG_IDX()`.

## Dependencies
includes `<linux/kernel.h>`, `"dma.h"`, `"assert_support.h"`, `"dma_private.h"`; `assert_support.h` validation.

## Integration points
Called through the `dma` public interface included by higher-level AtomISP CSS code.

## Risks
The helper trusts the connection enum/register index calculation; invalid connections or zero burst sizes are caught only by assertions, which may be compiled differently by environment.

## Test/build signals
Build coverage comes from compiling the AtomISP staging driver and its CSS support objects with these headers visible. Useful runtime signals are successful camera pipeline bring-up, no assertion failures on block IDs/base addresses, correct MMIO traces for the named registers, clean IRQ/event handling, and stable stream capture or diagnostic state dumps for this block.
