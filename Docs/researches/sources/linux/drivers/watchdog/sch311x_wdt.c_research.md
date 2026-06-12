# Research: sources/linux/drivers/watchdog/sch311x_wdt.c

## Purpose
This driver supports watchdogs integrated into SMSC SCH3112/SCH3114/SCH3116 Super-I/O chips. It detects the Super-I/O chip, creates a platform device, and exposes the watchdog as a miscdevice.

## Important APIs/Data Structures
- `sch311x_ioports[]` lists possible Super-I/O config ports.
- `sch311x_wdt_data` stores runtime register base, boot status, and an I/O spinlock.
- Super-I/O helpers enter/exit config mode and read/write config registers.
- Runtime registers `GP60`, `WDT_TIME_OUT`, `WDT_VAL`, `WDT_CFG`, and `WDT_CTRL` control watchdog function and status.
- `sch311x_wdt_set_heartbeat()` normalizes timeouts up to 255 minutes / 15300 seconds.
- A platform driver handles resource reservation and miscdevice registration after detection.

## Control Flow
Module init scans possible config ports, enters Super-I/O config mode, verifies device ID or `force_id`, selects logical device A, reads the runtime base, registers the platform driver, and creates a platform device. Probe reserves runtime I/O regions, stops the watchdog, disables keyboard/mouse watchdog interactions and interrupt mapping, validates timeout, records bootstatus from WDT_CTRL, and registers `/dev/watchdog`. Open starts the watchdog by setting timeout and routing GP60 to WDT function. Writes scan for magic `V` and refresh. Ioctls support status, bootstatus, enable/disable, keepalive, and set/get timeout. Close stops only after magic close; otherwise it refreshes and leaves running. Shutdown stops the watchdog.

## Dependencies
- Super-I/O config ports and SCH311x device IDs.
- I/O port access and request_region ownership.
- Platform-device framework used internally after manual detection.
- Miscdevice watchdog ABI.

## Integration Points
The driver bridges manual Super-I/O detection to a platform driver and registers `/dev/watchdog`. It reports bootstatus from hardware WDT status and supports a `force_id` module parameter for detection override.

## Risks
- Super-I/O probing and `force_id` can affect unrelated chips if used incorrectly.
- Timeout values over 255 seconds are rounded up to whole minutes.
- Keyboard/mouse watchdog interaction is explicitly disabled; board firmware expectations might differ.
- Global state supports one detected chip only.

## Test/Build Signals
Build requires I/O port, platform-device, miscdevice, and watchdog support. Runtime tests should cover detection on all config ports, force-id behavior, runtime region reservation, timeout rounding, bootstatus/status reporting, magic close, and shutdown stop.
