# Research: sources/linux/include/linux/mfd/davinci_voicecodec.h

## Purpose
This header defines the shared core interface for the TI DaVinci voice codec MFD. It describes the register map, FIFO/control bits, interrupt masks, and parent data used to split the hardware into VCIF and CQ93VC child devices.

## Important APIs/Data Structures
Important constants include `DAVINCI_VC_*` register offsets, control bits for ADC/DAC reset, FIFO enable/clear/mode, interrupt masks, codec gain/mute/power masks, and `DAVINCI_VC_CELLS`. `struct davinci_vc` stores the parent device, clock, memory base, regmap, MFD cells, and embedded `struct davinci_vcif`. `struct davinci_vcif` carries DMA channels and FIFO DMA addresses.

## Control Flow
The parent driver maps registers, enables the clock, fills MFD cells, and registers child devices. VCIF paths configure FIFO/DMA details, while codec paths update CQ93VC control registers through the shared regmap.

## Dependencies
The header depends on Linux bit macros, MFD core types, and fixed-width types. It forward-declares clocks, devices, platform devices, and regmap to keep consumers lightweight.

## Integration Points
It integrates the platform MFD driver with ALSA/ASoC codec and voice-interface children. DMA address fields connect the hardware FIFOs to platform DMA engine configuration.

## Risks
FIFO and interrupt mask constants are low-level hardware controls; wrong combinations can cause underrun/overrun or stuck interrupts. The typo-like `DAVINCI_VC_INT_WERROVF_MASKBIT` name is part of the public local header and should be used carefully.

## Test/Build Signals
Build signals include MFD, VCIF, and codec drivers compiling against the shared structs. Runtime signals are clean FIFO operation, DMA transfer progress, expected interrupt status/clear behavior, and codec power/mute controls taking effect.
