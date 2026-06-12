# Research: sources/linux/drivers/input/touchscreen/chipone_icn8505.c

## Purpose
`chipone_icn8505.c` drives ChipOne ICN8505 I2C touchscreens, including devices that need firmware uploaded into SRAM at boot or resume. It reports up to ten multitouch contacts and a softbutton as KEY_LEFTMETA.

## Important APIs/Data Structures
`struct icn8505_touch` and `struct icn8505_touch_data` define packed touch frames with slot, little-endian X/Y bytes, pressure/width, event code, softbutton, and count. `struct icn8505_data` stores the I2C client, input device, touchscreen properties, and generated firmware name. Transfer helpers support both normal 16-bit register addressing and programming-mode 24-bit register addressing at I2C address `0x30`.

Important APIs include raw `i2c_transfer()`, `firmware_request_platform()`, `crc32_be()`, unaligned little-endian helpers, input MT helpers, ACPI subsystem ID lookup, threaded IRQs, and PM callbacks.

## Control Flow
Probe requires IRQ, allocates state/input, enables ABS_MT X/Y and KEY_LEFTMETA, builds the firmware path from ACPI subsystem ID, loads/uploads firmware if the controller is not already running, reads resolution from config data, configures axes, parses touchscreen properties and requires nonzero maxima, initializes ten MT slots, requests the threaded IRQ, registers input, and stores client data.

Firmware upload always requests the firmware for caching, probes whether register `0x000a` already identifies a running controller, otherwise tries up to three uploads. Each upload enters programming mode via magic writes, enables CRC mode, writes firmware to SRAM in 32-byte chunks, checks uploaded length and CRC, and commands boot from SRAM. The IRQ reads touch data, clamps touch count, reports active update events into MT slots, reports KEY_LEFTMETA for softbutton value 1, and syncs. Suspend disables IRQ and writes hibernate; resume reloads firmware if needed and enables IRQ.

## Dependencies
The driver depends on I2C, firmware loading, ACPI matching, input MT, touchscreen helpers, IRQs, CRC32, and unaligned access helpers. It does not define an OF table; matching is ACPI ID `"CHPN0001"`.

## Integration Points
The firmware path is `chipone/icn8505-<subsystem>.fw`, where `<subsystem>` comes from ACPI subsystem ID or `"unknown"`. The driver name is `"chipone_icn8505"`. Input uses `client->name`, reports multitouch axes, and maps the softbutton to KEY_LEFTMETA.

## Risks
The firmware path is ACPI-derived and probe fails if firmware is unavailable or upload validation fails. Programming mode uses magic register addresses from an external vendor algorithm; renaming or reinterpreting them would be speculative. Transfer helper write buffers limit each write to 32 data bytes. Resume depends on firmware being cached or reloadable. Softbutton handling assumes code 1 means left meta.

## Test/Build Signals
Build with I2C, ACPI, firmware loader, CRC32, and input MT. Runtime validation should cover firmware request naming, successful programming-mode entry, SRAM length/CRC checks, normal register reads after boot, resolution reading, touch frame reporting for up to ten slots, KEY_LEFTMETA softbutton reporting, suspend hibernate write, and firmware re-upload on resume.
