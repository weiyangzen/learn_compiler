# Research: sources/linux/drivers/net/can/softing/softing_platform.h

## Purpose
This header defines the platform-data contract used by bus-specific Softing wrappers and the generic Softing platform driver.

## Important APIs/data structures
`struct softing_platform_data` describes manufacturer/product IDs, hardware generation, number of CAN buses, CPU frequency, bittiming limits, DPRAM size, product name, boot/load/app firmware offsets and target addresses, and optional reset/IRQ-enable callbacks. `fw_dir` defines the firmware directory prefix `softing-4.6/`.

## Control flow
The header has no executable flow. Bus wrappers populate this structure, then attach it to a platform device. The generic driver reads it during probe and throughout firmware boot, DPRAM setup, reset, IRQ enable, and netdev configuration.

## Dependencies
It includes Linux platform device declarations for callback signatures. It is included by `softing.h` and by `softing_cs.c`.

## Integration points
This is the stable boundary between discovery-specific code and the generic DPRAM driver. `softing_cs.c` fills instances for PCMCIA cards, and `softing_main.c` consumes the values.

## Risks
Incorrect firmware offsets, addresses, DPRAM size, or frequency values can cause firmware boot failure or bad timestamp/bittiming behavior. `nbus` must not exceed the generic driver's fixed two-netdevice array. Callback implementations must be valid for the parent bus device.

## Test/build signals
Build tests verify callback prototypes and structure users. Runtime validation comes from platform probe accepting data, firmware files loading at specified offsets, chip reset toggles working, and CAN netdevices reflecting `nbus` and timing limits.
