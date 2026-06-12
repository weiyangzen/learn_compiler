# Research: sources/linux/drivers/mfd/madera-core.c

## Purpose
`madera-core.c` is the shared MFD core for Cirrus Logic Madera audio codecs. It handles reset, regulators, clocks, boot polling, silicon ID verification, patch application, runtime PM, and registration of codec-specific child devices.

## Important APIs/Data Structures
Per-codec supply arrays and `struct mfd_cell` arrays describe child devices such as pinctrl, IRQ, micsupp, GPIO, extcon, codec, and optional LDO1. Public exports include `madera_name_from_type()`, `madera_dev_init()`, `madera_dev_exit()`, `madera_pm_ops`, and `madera_of_match`. The code uses two regmaps, one normal and one 32-bit.

## Control Flow
`madera_dev_init()` stores driver data, sets micbias metadata, copies platform data, gets clocks and reset GPIO, optionally registers LDO1, gets/enables supplies, releases reset, waits for boot, reads and validates silicon ID against the requested type, optionally soft-resets, waits for boot completion, reads revision, applies a chip patch, enables the 32 kHz clock, enables runtime PM, and adds child devices. Error paths unwind reset, regulators, clocks, and child devices in reverse order.

## Dependencies
The file depends on regmap, regulator, GPIO descriptors, clk bulk APIs, PM runtime, MFD core, OF matching, and patch/regmap definitions declared in `madera.h` and external chip table sources.

## Integration Points
`madera-i2c.c` and `madera-spi.c` allocate the bus-specific regmaps and call `madera_dev_init()`. Child codec, IRQ, GPIO, extcon, regulator, and micsupp drivers consume shared `struct madera` state.

## Risks
Reset/power timing is delicate, including CS47L15 reset errata and operation without a reset GPIO. Device type and silicon ID must agree or probe fails. LDO1 is deliberately not devm-managed to enforce shutdown order.

## Test/Build Signals
Build coverage should include each configured Madera codec family and bus frontend. Runtime signals include successful boot polling, correct silicon ID/revision logging, patch success, 32 kHz clock setup, PM runtime transitions, and child registration/removal.
