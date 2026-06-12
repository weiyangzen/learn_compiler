# Research: sources/linux/include/dt-bindings/pinctrl/lochnagar.h

## Purpose
Defines Lochnagar board pin IDs for Cirrus Logic Lochnagar pinctrl bindings.

## Important APIs/Data Structures
The header enumerates Lochnagar1 pins and Lochnagar2 pins, including codec/DSP resets, GPIOs, AIF/PSIA audio pins, UARTs, PDM/DMIC pins, I2C pins, clocks, standby, and `*_PIN_NUM_GPIOS` bounds.

## Control Flow
DTS pinctrl or GPIO references use these numeric IDs; the Lochnagar pinctrl driver maps them to board FPGA or codec-control routing.

## Dependencies
Self-contained; values are board/MFD pin indexes for Lochnagar variants.

## Integration Points
Integrated by Lochnagar MFD child devices, codec/DSP reset handling, audio routing, GPIO consumers, and board-level pinctrl states.

## Risks
Lochnagar1 and Lochnagar2 namespaces both start at zero but represent different hardware. Mixing variant constants can address the wrong pin or exceed the variant GPIO count.

## Test/Build Signals
Signals include pinctrl/GPIO provider registration, valid GPIO count, and correct reset, audio, UART, DMIC, and I2C routing on Lochnagar hardware.
