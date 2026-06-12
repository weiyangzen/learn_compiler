# Research: sources/linux/drivers/leds/leds-ns2.c

## Purpose
This file implements LaCie Network Space v2 dual-GPIO LED support. Each LED is controlled by command and slow GPIO lines connected to a CPLD, with modes for off, on, and SATA activity.

## Important APIs/Data Structures
`struct ns2_led_modval` maps a mode to command and slow GPIO levels. `struct ns2_led` stores the LED class device, GPIO descriptors, sleep capability, SATA flag, rwlock, mode count, and mode mapping table. `ns2_led_set_mode()` writes GPIO levels for a selected mode. The custom `sata` sysfs attribute toggles SATA activity behavior.

## Control Flow
Probe counts child nodes, allocates one state object per child, and registers each via `ns2_led_register()`. Registration gets `cmd` and `slow` GPIOs, parses packed `modes-map` triples, chooses blocking or nonblocking brightness callback based on GPIO sleep capability, reads the current GPIO state to derive initial brightness/SATA state, and registers the LED. Brightness zero selects off; nonzero selects SATA if enabled or normal on otherwise.

## Dependencies
The driver depends on GPIO descriptors, firmware-node properties, platform bus support, LED class APIs, rwlocks, and the local `leds.h` helper include. DT compatible is `"lacie,ns2-leds"`.

## Integration Points
Each DT child supplies `cmd` and `slow` GPIOs plus `modes-map`. User space sees LED class brightness and a custom `sata` attribute on each LED. The driver preserves hardware state at registration by reading the GPIO levels before setting initial class state.

## Risks
`fwnode_property_read_u32_array()` writes into a packed struct array cast as `void *`; this assumes the packed layout exactly matches triples of u32 values. The `sata` flag update is not protected by the GPIO rwlock, so concurrent brightness and SATA sysfs writes can race at the policy level. Unsupported or incomplete mode maps make mode setting silently return without changing GPIOs.

## Test/Build Signals
Build signals include GPIO and OF platform support. Runtime signals include successful parsing of `modes-map`, correct initial mode detection, registered `sata` sysfs files, and GPIO level changes matching off/on/SATA mode entries.
