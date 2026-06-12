# Research: sources/linux/drivers/input/touchscreen/goodix_berlin_core.c

## Purpose
`goodix_berlin_core.c` implements the transport-independent driver for Goodix Berlin touchscreen ICs. It powers the device, confirms boot access, validates firmware and IC information, registers a multitouch input device, handles IRQ events, exposes raw register sysfs access, and provides shared PM hooks.

## Important APIs/Data Structures
Important structures include `goodix_berlin_core`, firmware-version and IC-info layout structs, `goodix_berlin_event`, `goodix_berlin_header`, and `goodix_berlin_touch`. Public exports are `goodix_berlin_probe()`, `goodix_berlin_pm_ops`, and `goodix_berlin_groups`. Internal helpers validate 16-bit additive checksums, reject dummy bus data, parse IC info, and report slots.

## Control Flow
`goodix_berlin_probe()` allocates core state, gets reset GPIO and regulators, powers on, reads and validates firmware version, reads IC info to discover `touch_data_addr`, configures input, requests a threaded IRQ, and stores driver data. IRQ handling reads a header plus two contacts and checksum, validates the header, fetches remaining contacts for more than two fingers, validates contact checksum, reports active contacts, handles reset requests, and clears the status field. Suspend disables IRQ and powers off; resume powers on and reenables IRQ.

## Dependencies
The core depends on regmap, regulators, GPIO descriptors, input multitouch, touchscreen properties, bitfield helpers, and exported symbols for bus drivers.

## Integration Points
I2C/SPI transport files provide regmap instances and per-chip `goodix_berlin_ic_data`. Userspace integration is through the input device and an admin read/write binary `registers` attribute backed directly by regmap raw accesses.

## Risks
Only multitouch is implemented; comments explicitly exclude ESD management, firmware/config flashing, stylus, gesture, and revision B support. IC-info parsing walks variable-length sections and can fail if firmware layout changes. The register sysfs file is powerful and relies on admin permissions. Touch checksum handling is strict and may drop events on bus noise.

## Test/Build Signals
Build signals are `EXPORT_SYMBOL_GPL()` for probe/groups and exported simple PM ops. Runtime logs identify invalid firmware version checksums, bad IC info, unsupported request codes, invalid touch counts, and failed IRQ registration.
