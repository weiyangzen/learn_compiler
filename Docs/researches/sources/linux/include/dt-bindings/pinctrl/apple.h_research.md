# Research: sources/linux/include/dt-bindings/pinctrl/apple.h

## Purpose
Provides Apple pinctrl packing and unpacking helpers.

## Important APIs/Data Structures
The API includes `APPLE_PINMUX(pin, func)` plus `APPLE_PIN(pinmux)` and `APPLE_FUNC(pinmux)` accessors, packing the pin in the low 16 bits and function in the upper bits.

## Control Flow
DTS uses `APPLE_PINMUX` to encode a pin/function pair. The Apple pinctrl driver can decode the packed value using the same bit layout.

## Dependencies
Self-contained; values define the Apple pinctrl DT cell packing contract.

## Integration Points
Integrated by Apple SoC pinctrl state descriptions and drivers that route pins to alternate functions.

## Risks
The helper assumes pin IDs fit in 16 bits. Passing already-packed values or oversized pin IDs can corrupt the function field.

## Test/Build Signals
Signals include dtc preprocessing, pinctrl state probe, and peripherals appearing on the expected Apple SoC pins.
