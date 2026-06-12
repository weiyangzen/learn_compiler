# Research: sources/linux/sound/soc/ti/omap-dmic.h

## Purpose
This header defines the register offsets, bit fields, FIFO threshold constant, and clock ID enum for the OMAP DMIC controller used by `omap-dmic.c` and machine drivers that configure DMIC clocks.

## Important APIs/Data Structures
The main public data structure is `enum omap_dmic_clk`, with input clock IDs for pad, Slimbus, sync mux, and the output `abe_dmic_clk`. Macros define control bits such as uplink enables, output format, microphone polarities, clock divider encoding, reset, DMA enable, IRQ bits, and FIFO threshold maximum.

## Control Flow
The header has no executable control flow. Its constants drive the control flow in the DMIC DAI driver: start/stop toggles DMA and uplink enable bits, prepare writes format/polarity/divider fields, and clock setup accepts IDs from the enum.

## Dependencies
The header is standalone aside from standard C preprocessing and include guards. It is directly included by the DMIC CPU driver and by the ABE/TWL6040 machine driver for clock ID names.

## Integration Points
Machine drivers use `OMAP_DMIC_SYSCLK_PAD_CLKS` and `OMAP_DMIC_ABE_DMIC_CLK` through `snd_soc_dai_set_sysclk()`. The CPU driver uses all register and bit macros to access the controller MMIO layout.

## Risks
The constants encode hardware ABI, so mistakes in offsets or masks would produce silent hardware misconfiguration. The enum values must stay aligned with `omap_dmic_set_dai_sysclk()` switch cases.

## Test/Build Signals
Build coverage is compile-time: any typo breaks files that include it. Runtime confirmation is indirect through successful DMIC probe, clock configuration, and capture start using the register definitions.
