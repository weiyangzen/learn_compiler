# Research: sources/linux/drivers/staging/media/deprecated/atmel/atmel-isc-regs.h

## Purpose
`atmel-isc-regs.h` defines the memory-mapped register offsets and bitfields for Atmel ISC and Microchip XISC camera controller hardware. It is the low-level hardware register contract used by common and platform-specific ISC code.

## Important APIs/data structures
- Control/status offsets include `ISC_CTRLEN`, `ISC_CTRLDIS`, `ISC_CTRLSR`, and bit flags for capture, profile update, and histogram requests.
- PFE, clock, interrupt, DPC, WB, CFA, CC, GAM, scaler, CSC, CBC, subsampling, RLP, histogram, and DMA register groups are defined with offsets and masks.
- SoC-specific offset macros such as `ISC_SAMA5D2_*_OFFSET` and `ISC_SAMA7G5_*_OFFSET` let shared code address shifted register blocks.
- DMA packing and view macros define how frame data is written to memory.

## Control flow
The header has no executable flow. Runtime code combines these offsets and masks with regmap reads/writes to configure sampling polarity, pipeline blocks, DMA addresses, interrupts, histogram, color processing, and clocks.

## Dependencies
The macros use kernel helpers such as `BIT()` and `GENMASK()`. All Atmel ISC common/platform files depend on these definitions to program hardware consistently.

## Integration points
`atmel-isc-base.c` uses most pipeline, DMA, interrupt, histogram, and format packing definitions. `atmel-isc-clk.c` uses clock registers. SAMA5D2/SAMA7G5 files use offset and processing-register definitions for product-specific configuration.

## Risks
These are hardware ABI values; incorrect offsets or masks can corrupt controller state, DMA to bad layouts, lose interrupts, or misprogram color conversion. Some names contain historical typos such as `ISC_PFG_CFG0_BPS_*`, so refactoring for spelling could break users unless all references are updated.

## Test/build signals
Compile-time validation comes from all dependent drivers building. Runtime validation includes correct register access through regmap, successful capture DMA, working clock enable/status, and expected color/pipeline behavior on both SAMA5D2 and SAMA7G5.
