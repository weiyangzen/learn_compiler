# Research: sources/linux/drivers/watchdog/sbc_epx_c3.c

## Purpose
This legacy I/O-port watchdog driver supports the Winsystems EPX-C3 single-board computer. The source explicitly notes that the hardware cannot be probed and the module should only be used on the target board.

## Important APIs/Data Structures
- Control port `0x1ee` enables/disables the watchdog; pet port `0x1ef` refreshes it.
- Global `epx_c3_alive` enforces single-open.
- `epx_c3_start()`, `epx_c3_stop()`, and `epx_c3_pet()` perform simple port writes.
- `epx_c3_fops` implements miscdevice open/write/ioctl/release.
- `epx_c3_notifier` stops the watchdog during halt/down.

## Control Flow
Module init reserves the two I/O ports, registers a reboot notifier, and registers `/dev/watchdog`. Open fails if already open, optionally pins the module for nowayout, starts and pets the watchdog, and marks it alive. Writes pet when non-empty. Release stops only if nowayout is false. Ioctls expose support/status, enable/disable, keepalive, and fixed timeout reporting of one second.

## Dependencies
- Fixed EPX-C3 I/O ports and no discoverability.
- Miscdevice watchdog ABI and reboot notifier.
- I/O port access helpers.

## Integration Points
The driver is module-init based and registers `/dev/watchdog` directly. It supports `WDIOC_SETOPTIONS` for manual enable/disable and `WDIOC_KEEPALIVE`, but no timeout setting because hardware timeout is fixed.

## Risks
- Loading on non-EPX-C3 hardware can write arbitrary I/O ports.
- `epx_c3_alive` is an `int` without atomic bit operations or a lock, so open racing is less robust than other drivers.
- No magic-close protocol; release behavior is controlled solely by nowayout.
- Hardware timeout is one second, requiring frequent userspace pings.

## Test/Build Signals
Build requires I/O port, miscdevice, notifier, and watchdog headers. Runtime tests should verify port reservation, single-open behavior, fixed timeout reporting, enable/disable ioctls, and reboot notifier stop on actual EPX-C3 hardware.
