# Research: sources/linux/drivers/watchdog/machzwd.c

## Purpose
Legacy watchdog driver for MachZ ZF-Logic hardware. It manages two hardware watchdog counters, uses a kernel timer to keep hardware alive while userspace is healthy, and exposes `/dev/watchdog`.

## Important APIs/data structures
- Indexed I/O helpers access ZF registers at base `0x218`.
- Global state includes action bits, open flag, magic-close flag, `next_heartbeat`, port spinlock, and `zf_timer`.
- File operations implement write, ioctl, open, and close.
- Reboot notifier turns off the watchdog on shutdown paths.

## Control flow
Init reserves I/O ports, reads the ZF version, parses the reset action module parameter, registers a reboot notifier and miscdevice, and starts with hardware timers off. Open sets single-use state and starts the hardware/software timer flow. Writes update `next_heartbeat`, pinging both counters while the timer callback continues to reset hardware every half second until userspace expires. Ioctls expose support, keepalive, status, and timeout. Close disables only after magic close unless nowayout is set.

## Dependencies
Depends on x86 I/O ports, miscdevice watchdog ABI, spinlocks, kernel timers, reboot notifiers, and user-copy helpers.

## Integration points
Uses `/dev/watchdog` via miscdevice and hardware I/O ports directly. The `action` module parameter maps timeout behavior to SCI/NMI/SMI/reset outputs.

## Risks
The software timer layer must be synchronized with userspace heartbeat state. Action selection can change hardware side effects. I/O locking is required around indexed port access. Legacy close/ioctl handling lacks watchdog-core safeguards.

## Test/build signals
Build on platforms with MachZ ZF-Logic I/O. Runtime signals include version detection, I/O region reservation, periodic hardware reset writes, magic-close behavior, and selected reset action.
