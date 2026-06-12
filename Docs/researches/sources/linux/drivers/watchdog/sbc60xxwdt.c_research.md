# Research: sources/linux/drivers/watchdog/sbc60xxwdt.c

## Purpose
This legacy I/O-port watchdog driver supports 60xx single-board computer watchdog hardware. Because the hardware timeout can be very short, the driver emulates a longer userspace heartbeat with a kernel timer that periodically pings the hardware.

## Important APIs/Data Structures
- Module parameters `wdt_start` and `wdt_stop` define the board-specific I/O ports.
- `timer` calls `wdt_timer_ping()` every roughly 250 ms while userspace heartbeats remain valid.
- Global `next_heartbeat`, `wdt_is_open`, and `wdt_expect_close` track software watchdog state.
- `wdt_fops` implements the classic miscdevice watchdog ABI.
- `wdt_notifier` disables the watchdog on system halt/down.

## Control Flow
Module init validates the userspace timeout, reserves the start port and optionally the stop port, registers a reboot notifier, and registers `/dev/watchdog`. Open enforces single-open, optionally pins module, initializes `next_heartbeat`, and starts the kernel ping timer. Timer callback reads the start port to ping hardware until `next_heartbeat` expires. Writes scan for magic `V` if allowed and extend `next_heartbeat`. Close disables the hardware only after magic close; otherwise it deletes the timer and leaves the hardware unpatted. Ioctls support enable/disable, keepalive, and set/get timeout.

## Dependencies
- Hardcoded/default I/O ports, with optional module override.
- Kernel timer and jiffies.
- Miscdevice watchdog ABI and reboot notifier.

## Integration Points
The driver registers `/dev/watchdog` directly and uses a kernel timer as an intermediary between userspace heartbeat cadence and the short hardware pulse requirement. The reboot notifier calls the same turnoff path as magic close.

## Risks
- The driver cannot probe hardware presence; wrong port parameters can affect unrelated I/O devices.
- Timer scheduling delays after a valid heartbeat could still risk reset because the hardware timeout is short.
- Port `0x45` cannot be reserved because the kernel already owns it, so stop-port access may be unreserved.
- Global state supports only one device.

## Test/Build Signals
Build requires I/O port support, timers, miscdevice, and watchdog headers. Runtime tests should validate requested regions, timeout bounds, kernel timer pings, magic-close behavior, reboot notifier, and behavior when userspace heartbeat expires.
