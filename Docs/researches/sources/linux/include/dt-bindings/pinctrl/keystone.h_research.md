# Research: sources/linux/include/dt-bindings/pinctrl/keystone.h

## Purpose
Defines TI Keystone pinctrl mux modes, buffer class, pull flags, and IOPAD offset helpers.

## Important APIs/Data Structures
The API includes mux modes 0-5, buffer classes B-E, pull disable/up/down flags, `KEYSTONE_IOPAD_OFFSET(pa, offset)`, and `K2G_CORE_IOPAD(pa)` for K2G core pad offsets.

## Control Flow
DTS pinctrl entries use mux/electrical constants and address helper macros; the Keystone pinctrl driver programs the resulting padconf offsets and bitfields.

## Dependencies
Self-contained; values encode Keystone padconf layout and K2G base offset conventions.

## Integration Points
Integrated by Keystone/K2G board DTS pin states for GPIO and peripheral muxing.

## Risks
Physical-address helper macros assume the correct base offset. Using an address from the wrong padconf region yields a plausible but wrong offset.

## Test/Build Signals
Signals include successful DT preprocessing, pinctrl state application, and working peripheral pins with expected buffer and pull configuration.
