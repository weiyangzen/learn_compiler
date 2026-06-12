# Research: sources/linux/drivers/hwmon/smpro-hwmon.c

## Purpose

This file implements the Ampere Altra SMPro platform hwmon driver. It exposes SoC, VRD, DIMM, RCA temperature, voltage, current, and power telemetry from an SMPro regmap.

## Important APIs and Data Structures

`struct smpro_hwmon` stores the regmap. `struct smpro_sensor` maps each logical channel to a primary register, optional extension or threshold register, and label string. Static arrays define 13 temperature channels, five voltage channels, five current channels, and five power channels. Read helpers convert register values to hwmon units: temperatures are sign-extended and multiplied by 1000, voltage/current use low 15 bits as mV or mA, and power combines watt and milliwatt registers into microwatts.

## Control Flow

Probe allocates state, obtains the parent regmap, and registers a hwmon device named `smpro_hwmon`. The hwmon read dispatcher calls type-specific helpers, while `read_string` returns static channel labels. Visibility mostly returns read-only attributes, but temperature channels are hidden if the primary register read fails or returns `0xffff`.

## Dependencies

The driver depends on platform devices, parent regmap access, hwmon info callbacks, bit operations, and device-managed allocation.

## Integration Points

The platform driver name is `smpro-hwmon`; it is expected to be created by an Ampere SMPro parent device that owns the regmap. It uses standard hwmon attributes for temperature labels and critical limits, voltage labels, current labels, and power labels.

## Risks

Visibility performs live regmap reads, so sysfs attribute creation can depend on transient firmware/register availability. Only temperature channels are hidden for `0xffff`; voltage, current, and power channels are always visible and may report placeholder data if firmware uses a similar sentinel. Power reads require two separate registers and can combine non-atomic samples. There are no write paths.

## Test and Build Signals

Build requires regmap, platform, and hwmon. Tests should verify label ordering, unit conversions, hidden temperature sentinel behavior, critical threshold channels, parent-regmap absence, regmap error propagation, and power composition from watt and milliwatt registers.
