# Research: sources/linux/include/linux/mfd/menelaus.h

## Purpose
This header exposes platform hooks and control APIs for the Menelaus power-management chip. It focuses on MMC slot control, voltage rail programming, slot selection, VCORE hardware limits, and regulator sleep configuration.

## Important APIs/Data Structures
`struct menelaus_platform_data` carries an optional `late_init()` callback. Public APIs include MMC callback registration/unregistration, MMC open-drain and slot control, rail setters for VMEM/VIO/VMMC/VAUX/DCDC, slot selection and slot-pin status access, VCORE hardware roof/floor configuration, and `menelaus_set_regulator_sleep()`. Sleep-enable bit macros define which regulators are enabled in sleep.

## Control Flow
Board or subsystem code registers callbacks and invokes Menelaus control functions after the Menelaus driver is available. MMC card-state changes can call the registered callback. Rail setter calls convert requested millivolts or slot state into chip register writes in the implementation.

## Dependencies
The file forward-declares `struct device` and relies on kernel integer types such as `u8` and `u32`. It does not include the implementation details for the underlying bus or register map.

## Integration Points
MMC integration uses callback and slot-control APIs. Power/regulator integration uses the voltage setter APIs and sleep bit mask. Platform integration uses `late_init()` for board-specific sequencing after the Menelaus core probes.

## Risks
The APIs are global extern functions rather than a handle-based interface, so call ordering relative to driver probe matters. Voltage setters take millivolts but valid ranges are not encoded in the header. Sleep bit masks can affect multiple rails at once through a single `u32` value.

## Test/Build Signals
Build signals are successful compilation of board and MMC/power users. Runtime signals include non-error returns from voltage setters, correct MMC card-detect callback behavior, expected slot pin states, and suspend/resume behavior matching configured regulator sleep bits.
