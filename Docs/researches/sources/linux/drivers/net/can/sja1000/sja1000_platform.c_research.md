# Research: sources/linux/drivers/net/can/sja1000/sja1000_platform.c

## Purpose
This file provides a platform-bus and Device Tree adapter for SJA1000 controllers. It maps platform resources, interprets platform data or OF properties, selects register width accessors, applies SoC-specific quirks, and registers the device with the shared SJA1000 core.

## Important APIs/data structures
`struct sja1000_of_data` supplies optional private size and initialization callback for compatible-specific behavior. `struct technologic_priv` holds a spinlock for Technologic indirect 16-bit register access. Accessors handle 8-, 16-, 32-bit spaced registers and Technologic address/data cycles. OF match data covers `nxp,sja1000`, `renesas,rzn1-sja1000`, and `technologic,sja1000`.

## Control flow
Probe requires either platform data or an OF node, maps the first memory resource, obtains an IRQ, optionally enables a clock, allocates the netdevice, fills IRQ flags, clock, OCR, CDR, register accessors, and quirks, then calls `register_sja1000dev()`. OF population reads `reg-io-width`, `nxp,external-clock-frequency`, output-mode/config, clock-out frequency, and comparator-bypass properties. Remove unregisters and frees the SJA1000 netdevice.

## Dependencies
It depends on platform resources, `devm_platform_get_and_ioremap_resource()`, optional clocks, OF/property APIs, SocketCAN platform data, Linux I/O accessors, and the SJA1000 core.

## Integration points
The file integrates board files or Device Tree nodes with the core SJA1000 netdevice implementation. Renesas RZ/N1 integration adds `SJA1000_QUIRK_NO_CDR_REG` and reset-on-overrun behavior. Technologic integration uses the board-private area allocated by `alloc_sja1000dev()`.

## Risks
Quirk flags are checked before compatible-specific `init()` runs for IRQ flag adjustment, so ordering matters for any new quirk that affects IRQ setup. OF property interpretation sets hardware-facing OCR/CDR bits directly; invalid values can produce unusable clock or output modes. Register width mismatches lead to silent wrong register access.

## Test/build signals
Build signals come from `CONFIG_CAN_SJA1000_PLATFORM` style integration and OF match table references. Runtime signals include successful platform probe, nonzero clock rate, correct IRQ trigger behavior, and CAN communication across 8/16/32-bit register-spacing variants.
