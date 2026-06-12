# Research: sources/linux/drivers/watchdog/pcwd.c

## Purpose
This file implements the legacy ISA Berkshire PC Watchdog driver. It auto-detects one ISA watchdog card, supports revision A and C hardware, provides `/dev/watchdog`, optionally exposes `/dev/temperature`, and uses a kernel timer to keep the hardware watchdog alive while userspace heartbeat is valid.

## Important APIs/data structures
`pcwd_private` stores firmware string, revision, temperature support, command-mode state, boot status, I/O address, I/O lock, ping timer, and next userspace heartbeat deadline. `heartbeat_tbl` maps DIP switches to default heartbeat values. `pcwd_fops` implements watchdog file operations; `pcwd_temp_fops` implements temperature reads. `pcwd_isa_driver` provides ISA match, probe, remove, and shutdown callbacks.

## Control flow
ISA match probes candidate I/O ports and watches heartbeat bits change. Probe limits support to one card, determines revision, reserves the correct I/O range, reads and clears boot status, initializes the ping timer, stops the board, detects temperature support, reads firmware/options, chooses heartbeat from module parameter or DIP switches, registers optional temperature miscdevice, and registers `/dev/watchdog`. Open starts the board and sets heartbeat deadline. A timer pings hardware every roughly 500 ms only while userspace has refreshed before `next_heartbeat`. Write and `WDIOC_KEEPALIVE` extend the deadline. Magic close stops the board; unexpected close keeps it alive. Revision-specific command-mode helpers read firmware, options, status, and temperature.

## Dependencies
The driver depends on ISA bus support, I/O port access, kernel timers, spinlocks, miscdevice registration, watchdog ioctl constants, reboot/poweroff helpers, and uaccess.

## Integration points
It integrates with userspace through `/dev/watchdog` and optional `/dev/temperature`. ISA auto-probing uses fixed legacy ports `0x270`, `0x350`, and `0x370`. Revision C supports command-mode operations not available on revision A.

## Risks
Only one card is supported because all state and `WATCHDOG_MINOR` are global. The timer-mediated design means hardware pings continue until userspace heartbeat expires, then deliberately stop. Temperature panic may call `kernel_power_off()` from status polling. Legacy probing can conflict with other devices if I/O addresses overlap.

## Test/build signals
Build signals include ISA and miscdevice support. Runtime signals include heartbeat-bit detection, revision detection, firmware/options logging for revision C, bootstatus reporting, periodic timer pings, optional temperature miscdevice registration, and correct behavior when userspace stops sending keepalives.
