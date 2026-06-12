# Research: sources/linux/drivers/watchdog/it8712f_wdt.c

## Purpose
Legacy miscdevice watchdog for the ITE IT8712F Super-I/O chip. It discovers the Super-I/O device, uses the game-port “DogFood” address for pinging, and exposes the classic `/dev/watchdog` ABI.

## Important APIs/data structures
- Super-I/O helpers enter/exit configuration mode and read/write indexed registers at ports `0x2e/0x2f`.
- Global state tracks `max_units`, `margin`, `revision`, DogFood `address`, open bit, and magic-close state.
- File operations implement write, ioctl, open, and release.
- Reboot notifier disables the watchdog on halt/poweroff when nowayout is false.

## Control flow
Init finds the IT8712F, activates the game-port logical device, reads base address and revision, reserves the DogFood port, disables the watchdog, registers a reboot notifier, and registers the miscdevice. Open enforces single use and enables the watchdog. Enabling writes control/config/timeout Super-I/O registers, exits config mode, and pings via the DogFood address. Writes ping and parse `V` for magic close. Ioctls report support/status, keepalive, set/get timeout, and bounds-check timeout against 8- or 16-bit hardware width. Release disables only after magic close unless nowayout is set.

## Dependencies
Depends on x86 I/O ports, Super-I/O config protocol, miscdevice watchdog ABI, reboot notifiers, and user-copy helpers.

## Integration points
Creates legacy `/dev/watchdog` with `WATCHDOG_MINOR`; it does not use the modern watchdog core. The hardware ping path integrates through game-port reads when configured by `wdt_control_reg`.

## Risks
Super-I/O access must be serialized with `request_muxed_region`. Revision-dependent 8/16-bit timeout width affects bounds. The open error path does not clear the open bit if enabling fails. Legacy misc watchdog code has more manual ABI handling than watchdog-core drivers.

## Test/build signals
Build on systems with I/O-port support. Runtime signals include chip detection logs, DogFood region reservation, miscdevice registration, ioctl status reads, timeout programming in seconds/minutes, and reboot-notifier disable behavior.
