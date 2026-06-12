# Research: sources/linux/include/dt-bindings/pinctrl/brcm,pinctrl-stingray.h

## Purpose
Defines Broadcom Stingray pinmux modes and pad-configuration attribute bitfields.

## Important APIs/Data Structures
The public constants include alternate mux modes for Nitro, NAND, PNOR, and GPIO, plus pad flags and masks for slew rate, drive strength from 2 mA to 16 mA, pull-up/down, input-path disable, and hysteresis.

## Control Flow
DTS pinctrl entries combine mode and pad attributes; the Stingray pinctrl driver writes mux and pad configuration registers using these bitfields.

## Dependencies
Self-contained; values follow Stingray mux and pad-control encodings.

## Integration Points
Integrated by Broadcom Stingray board DTS pin states for storage, GPIO, and SoC-specific interfaces.

## Risks
The file provides both value and mask constants. Accidentally using masks as desired values can set fields incorrectly. Pull-up and pull-down can be independently enabled, so invalid combinations need driver or schema policing.

## Test/Build Signals
Signals include DT validation, pinctrl probe, and correct pad drive, pull, input, hysteresis, and mux behavior.
