# Research: sources/linux/include/linux/mfd/lochnagar1_regs.h

## Purpose
This header defines the Lochnagar 1 register map and bit-field masks for audio interface routing, clock selection, GPIO routing, reset, LEDs, and I2C control.

## Important APIs/Data Structures
There are no structs or functions. Register macros include codec AIF selections, codec MCLK selections, codec/DSP/external AIF control, DSP clock/AIF selection, GF/PSIA/SPDIF AIF routing, GF GPIO registers, reset, LEDs, and I2C control. Field macros define source selection masks/shifts, AIF enable bits, LRCLK/BCLK direction bits, MCLK enable bits, DSP clock enables, reset bits, LED controls, and routing-related masks.

## Control Flow
Lochnagar 1 consumers program source-selection registers to route audio clocks/data between codec, DSP, GF, PSIA, and SPDIF endpoints, enable or set direction on AIF clocks, control resets/LEDs, and manage I2C routing.

## Dependencies
It is a macro-only register header and relies on standard kernel bit/mask handling in consumers. It is selected by Lochnagar core code after board type detection.

## Integration Points
Lochnagar 1 clock, pinctrl/GPIO, audio routing, and MFD child drivers include this map. The common `lochnagar.h` parent provides the regmap and board identity.

## Risks
Many route controls are simple source IDs with shared fields; wrong source values can silently disconnect audio paths. AIF direction bits must match the connected endpoint to avoid bus contention. Reset and I2C control registers have board-wide side effects.

## Test/Build Signals
Build signal is compilation of Lochnagar 1-specific consumers. Runtime signals include correct route writes through regmap, functioning AIF clock/data paths, GPIO source selection, LED/reset behavior, and no audio bus contention.
