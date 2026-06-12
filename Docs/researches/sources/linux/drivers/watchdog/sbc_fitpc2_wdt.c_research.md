# Research: sources/linux/drivers/watchdog/sbc_fitpc2_wdt.c

## Purpose
This legacy miscdevice driver supports the CompuLab SBC-FITPC2 watchdog. It uses DMI board-name detection and command/data I/O ports to enable, disable, and refresh the watchdog.

## Important APIs/Data Structures
- Command port `0x4c` and data port `0x48` implement a small command protocol.
- `IFACE_ON_COMMAND` toggles interface/watchdog control; `REBOOT_COMMAND` sets reboot timeout.
- `wdt_status` tracks in-use and OK-to-close bits; `wdt_lock` serializes command sequences.
- `wdt_send_data()` writes data, sleeps, writes command, and sleeps again.
- `fitpc2_wdt_fops` implements `/dev/watchdog` operations.

## Control Flow
Module init checks `DMI_BOARD_NAME` for `SBC-FITPC2`, reserves command and data ports, validates margin 31..255 seconds, and registers the miscdevice. Open enforces single-open, clears OK-to-close, and enables the watchdog. Writes scan for magic `V` if nowayout is false, then re-enable/reload the watchdog. Ioctls support keepalive and set/get timeout; set-timeout validates 31..255 seconds and reloads. Release disables only when OK-to-close is set; otherwise it reloads and leaves the watchdog running.

## Dependencies
- DMI board-name support.
- Fixed I/O ports `0x4c` and `0x48`.
- Miscdevice watchdog ABI.
- Sleepable command protocol, protected by a mutex.

## Integration Points
The driver exposes `/dev/watchdog` directly. It does not use a reboot notifier, so shutdown behavior relies on normal close/ioctl paths rather than automatic halt cleanup.

## Risks
- DMI string matching is the only hardware detection; board-name variations can block valid hardware or allow false positives.
- Command protocol includes fixed sleeps of 200 ms and 100 ms, making operations slow and unsuitable for atomic context.
- Nowayout write path sets `len = 0` before returning, so writes under nowayout report zero bytes even though they reload the watchdog.
- Timeout range starts at 31 seconds, which may surprise generic watchdog tooling.

## Test/Build Signals
Build requires DMI, I/O port, miscdevice, mutex, and watchdog support. Runtime tests should check DMI gating, port reservation, timeout bounds, command sequencing, magic-close behavior, and nowayout write return behavior.
