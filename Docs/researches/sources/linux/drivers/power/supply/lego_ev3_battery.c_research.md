# Research: sources/linux/drivers/power/supply/lego_ev3_battery.c

## Purpose
This file implements a battery monitor for LEGO MINDSTORMS EV3. It reads voltage and current from IIO channels, determines battery technology from a rechargeable-detection GPIO, and exposes basic battery measurements and design limits.

## Important APIs and Data Structures
`struct lego_ev3_battery` stores `"voltage"` and `"current"` IIO channels, a `"rechargeable"` GPIO, the registered power supply, technology, and design voltage bounds.

`lego_ev3_battery_get_property()` reports technology, voltage, max/min design voltage, current, and scope. Voltage conversion applies the hardware divider, transistor drop, and shunt drop. Current conversion scales the IIO channel through the sense circuit.

`lego_ev3_battery_set_property()` allows writing `TECHNOLOGY` only once, from unknown to NiMH, for rechargeable AA packs that cannot be automatically detected.

## Control Flow
`lego_ev3_battery_probe()` allocates state, gets both IIO channels and the rechargeable GPIO, reads the GPIO once, sets technology and design voltage limits for Li-ion rechargeable packs or unknown/alkaline AA packs, then registers `"lego-ev3-battery"`.

At runtime, property reads synchronously sample IIO channels. The writable technology path can adjust technology and voltage bounds to NiMH if the initial state was unknown.

## Dependencies
The driver depends on platform devices, IIO consumers, GPIO descriptors, OF/device properties, and power-supply core APIs.

## Integration Points
The OF compatible is `"lego,ev3-battery"`. Source-local registration uses `module_platform_driver(lego_ev3_battery_driver)`. User space can optionally set the technology property once for NiMH packs.

## Risks
The design voltage constants for EV3 packs are hard-coded. The rechargeable GPIO is read only at probe because changing it requires battery removal. Writable technology is deliberately one-way, so incorrect early user-space configuration cannot be reverted without reprobe.

## Test and Build Signals
Build signals visible in this source are `module_platform_driver()`, `MODULE_DEVICE_TABLE(of, ...)`, and module metadata. Runtime signals include successful IIO and GPIO acquisition, sane voltage/current scaling, and writeability of `TECHNOLOGY` only when the detected technology is unknown. No local tests are included.
