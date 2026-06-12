# Research: sources/linux/sound/soc/ti/omap-mcpdm.h

## Purpose
This header defines OMAP McPDM register offsets, IRQ/DMA/control bit fields, FIFO limits, downlink offset macros, and the exported function for configuring downlink offset cancellation.

## Important APIs/Data Structures
The public API is `omap_mcpdm_configure_dn_offsets(struct snd_soc_pcm_runtime *rtd, u8 rx1, u8 rx2)`. Register macros cover revision, IRQ, DMA, control, data, FIFO, and downlink offset registers. Bit macros encode uplink/downlink channel enables, reset bits, watchdog, FIFO thresholds, and RX1/RX2 offset values.

## Control Flow
The header has no executable control flow. Its macros are used by `omap-mcpdm.c` to start/stop hardware, enable DMA/IRQs, set FIFO thresholds, and program offset cancellation.

## Dependencies
It depends on ASoC type declarations through including users because the exported prototype references `struct snd_soc_pcm_runtime`.

## Integration Points
The ABE/TWL6040 machine driver calls the exported offset function after reading TWL6040 trim values. The McPDM CPU driver uses every register and mask definition to access hardware.

## Risks
The bit layout is hardware ABI. Incorrect masks would affect PDM channel enable, reset sequencing, or offset cancellation. The channel-enable macros use one-based channel numbers, while the driver also builds masks manually; callers must avoid mixing assumptions.

## Test/Build Signals
Compile-time validation comes through `omap-mcpdm.c` and machine drivers. Runtime confirmation is successful McPDM stream startup and correct offset cancellation programming when the machine driver calls the exported function.
