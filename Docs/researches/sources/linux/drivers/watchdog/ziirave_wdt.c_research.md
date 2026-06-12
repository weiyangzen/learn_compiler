# Research: sources/linux/drivers/watchdog/ziirave_wdt.c

## Purpose
This file implements the Zodiac/Zii RAVE switch watchdog processor driver over I2C. It registers a watchdog device, exposes firmware/bootloader/reset-reason sysfs attributes, and supports firmware update via an Intel HEX firmware image.

## Important APIs/data structures
`struct ziirave_wdt_data` stores a sysfs mutex, watchdog device, bootloader and firmware revisions, and reset reason. Watchdog ops are start, stop, ping, set_timeout, and get_timeleft. Firmware helpers implement bootloader entry, packet writes, page-boundary splitting, readback verification, download end, and processor reset.

## Control flow
Probe checks SMBus functionality, allocates state, initializes watchdog bounds and sysfs groups, obtains timeout from module/OF/device/default, writes timeout, applies nowayout, records client data, moves initial state to stopped if needed, configures optional reset pulse duration, reads firmware/bootloader versions and reset reason, validates the reason string, and registers the watchdog. Sysfs show methods report cached versions/reason under mutex. Writing `update_firmware` requests `ziirave_wdt.fw`, jumps to bootloader, downloads records as 16-byte packets with checksum and ACK, verifies flash contents, ends download, resets the processor, refreshes firmware version, and restores timeout.

## Dependencies
The driver depends on I2C SMBus byte, byte-data, and block-write operations; firmware loader support for Intel HEX; watchdog core; OF property `reset-duration-ms`; sysfs attribute groups; and unaligned little-endian helpers.

## Integration points
It binds to I2C id `rave-wdt` and OF compatible `zii,rave-wdt`. Userspace integrates through the generic watchdog device and device sysfs attributes for firmware metadata and update triggering.

## Risks
Firmware update is high-risk: interruption, bad ACK handling, or verification mismatch can leave the watchdog processor in bootloader or inconsistent state. The sysfs store ignores the written buffer content and always loads a fixed firmware name. Reset reason indexing must stay aligned with firmware values. Timeout is one byte, bounded 3..255 seconds. I2C errors during probe prevent watchdog registration.

## Test/build signals
Build requires I2C, firmware loader, IHEX, sysfs, and watchdog core. Tests should cover SMBus capability rejection, timeout source precedence, reset-duration validation, initial-state stop, reset-reason validation, watchdog start/stop/ping/timeleft, sysfs version reads, and firmware update success/failure/verify paths.
