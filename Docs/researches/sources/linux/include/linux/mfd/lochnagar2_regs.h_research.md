# Research: sources/linux/include/linux/mfd/lochnagar2_regs.h

## Purpose
This header defines the Lochnagar 2/2S register map and masks for audio interfaces, clock routing, GPIO muxing, reset, analogue paths, SPDIF, current monitor, power, microphone/VDD regulators, and soundcard AIF control.

## Important APIs/Data Structures
There are no structs or functions. Register groups include codec/DSP/PSIA/GF/SPDIF/USB/ADAT AIF controls, MCLK controls, extensive GPIO source registers, GPIO channel status/source registers, minicard resets, analogue path controls, communications/SPDIF controls, IMON configuration/data, power control, MICVDD and VDDCORE_CDC controls, and soundcard AIF control. Field macros define AIF enable/clock direction/source, clock enable/source, GPIO source/channel status, reset bits, analogue update/status bits, micbias sources, SPDIF mode/reset, IMON control/status/data, power enable, and regulator enable/voltage selection.

## Control Flow
Drivers use the map to route clocks and serial audio data, select GPIO signal sources, apply analogue path updates, control codec/DSP resets, configure current-monitor measurements, and enable/set Lochnagar-managed power rails.

## Dependencies
It is macro-only and depends on consumer code for regmap access and bitfield updates. Board type detection from the common Lochnagar core determines when these definitions are valid.

## Integration Points
Lochnagar 2 audio routing, clock, GPIO/pinctrl, regulator, current-monitor, and board-control children share this header. It complements `lochnagar.h`, which provides the shared parent and update helper.

## Risks
The GPIO routing table is large and easy to misindex. Analogue path updates have explicit update/status bits, so missing a poll or update request can leave stale routing. Power/regulator and reset controls affect attached codec/DSP hardware and must be sequenced with child driver expectations.

## Test/Build Signals
Build signal is compilation of Lochnagar 2/2S consumers. Runtime signals include successful route and clock selection, GPIO channel status matching selected sources, analogue update completion, IMON data ready, regulator voltage/enable behavior, and expected reset/SPDIF operation.
