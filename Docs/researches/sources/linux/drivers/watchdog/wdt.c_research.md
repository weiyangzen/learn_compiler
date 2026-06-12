# Research: sources/linux/drivers/watchdog/wdt.c

## Purpose
This is the ISA Industrial Computer Source WDT500/501 watchdog driver. It programs the board counters through fixed I/O ports, exposes a legacy `/dev/watchdog` miscdevice, and optionally exposes temperature readings for WDT501.

## Important APIs/data structures
The driver uses global module parameters for `io`, `irq`, `heartbeat`, `nowayout`, `tachometer`, and `type`. Counter helpers `wdt_ctr_mode()` and `wdt_ctr_load()` program the hardware. Operational helpers are `wdt_start()`, `wdt_stop()`, `wdt_ping()`, `wdt_set_heartbeat()`, status and temperature readers, interrupt handler, miscdevice file operations, and a reboot notifier.

## Control flow
Init validates card type and heartbeat, requests the I/O region and IRQ, registers a reboot notifier, registers optional temperature and watchdog miscdevices, and reports configuration. Open enforces single-open and starts the counters. Writes scan for magic close when allowed and ping. Ioctls expose support, status, bootstatus, keepalive, set/get timeout. Release stops only after magic close; unexpected close pings and leaves the card running. Interrupts decode alarm/status bits and may trigger emergency restart if software reboot is enabled.

## Dependencies
It depends on legacy x86-style I/O port access, `wd501p.h`, miscdevice/watchdog ioctl APIs, IRQ handling, reboot notifiers, and module parameters. It does not use the generic watchdog core registration model.

## Integration points
Userspace integrates through `/dev/watchdog` and optional `/dev/temperature`. Hardware integration requires manually supplied I/O base and IRQ because probing is not reliable.

## Risks
The driver assumes exclusive access to raw I/O ports and one global device. Wrong `io`, `irq`, or `type` parameters can touch unrelated hardware. Some WDT501 status bits are active-low. Magic-close handling and nowayout semantics are implemented manually. The temperature device copies only one byte of an integer, preserving a legacy ABI quirk.

## Test/build signals
Build requires ISA-style I/O and watchdog miscdevice support. Hardware tests should validate counter programming, interrupt behavior, WDT500 vs WDT501 status mapping, tachometer option, magic close, reboot notifier stop, and invalid heartbeat/type paths.
