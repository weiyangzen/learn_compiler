# Research: sources/linux/drivers/leds/trigger/ledtrig-disk.c

## Purpose
This trigger provides disk activity LED events, split into generic disk, read, and write triggers.

## Important APIs/Data Structures
It defines `ledtrig_disk`, `ledtrig_disk_read`, and `ledtrig_disk_write` with `DEFINE_LED_TRIGGER()`. `ledtrig_disk_activity(bool write)` is exported for storage code.

## Control Flow
Init registers all three triggers at device init time. `ledtrig_disk_activity()` pulses the generic disk trigger and either the read or write trigger depending on the `write` argument.

## Dependencies
The file depends on LED trigger APIs and is configured behind `ATA` in Kconfig.

## Integration Points
Storage code calls `ledtrig_disk_activity()` to blink LEDs configured with disk-related triggers. Other platform LED drivers can set disk as a default trigger.

## Risks
The function encodes only binary read/write activity and does not expose device identity, throughput, or queue depth. Trigger users are global rather than tied to a particular disk.

## Test/Build Signals
Build requires `CONFIG_LEDS_TRIGGER_DISK`. Runtime signals are `disk-activity`, `disk-read`, and `disk-write` trigger names and LED pulses during disk I/O.
