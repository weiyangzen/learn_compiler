# Research: sources/linux/drivers/watchdog/wdt_pci.c

## Purpose
`wdt_pci.c` is the PCI variant of the Industrial Computer Source PCI-WDT500/501 watchdog driver. It discovers the AccessIO watchdog card via PCI, programs board counters and outputs, and exposes legacy watchdog and optional temperature miscdevices.

## Important APIs/data structures
The driver uses a PCI ID table for `PCI_VENDOR_ID_ACCESSIO` and `PCI_DEVICE_ID_ACCESSIO_WDG_CSM`, global `io` and `irq`, a single-device `dev_count`, `open_lock`, `expect_close`, heartbeat configuration, card `type`, and `tachometer`. Hardware operations are `wdtpci_start()`, `wdtpci_stop()`, `wdtpci_ping()`, `wdtpci_set_heartbeat()`, status and temperature readers, and `wdtpci_interrupt()`.

## Control flow
PCI probe enforces a single device, validates type, enables the PCI device, requests BAR 2, records I/O base and IRQ, requests a shared IRQ, validates heartbeat, registers a reboot notifier, registers optional temperature and watchdog miscdevices, and logs configuration. Open enforces single-open, optionally pins the module for nowayout, and starts the card. Writes scan for magic close and ping. Ioctls expose support, status, bootstatus, keepalive, and timeout. Remove tears down miscdevices, notifier, IRQ, BAR, and PCI enable state.

## Dependencies
It depends on the PCI core, I/O port access, `wd501p.h`, `udelay()` hardware timing, miscdevice/watchdog ioctls, IRQ handling, and reboot notifier infrastructure.

## Integration points
Userspace sees `/dev/watchdog` and optional `/dev/temperature`. PCI matching binds the driver automatically to supported AccessIO devices. Shutdown/halt stops the card through the reboot notifier.

## Risks
Only one card is supported because the legacy miscdevice minor is global. Probe increments `dev_count` before several failure exits and does not decrement on early failures, which can affect later bind attempts. Raw I/O sequencing and active-low status interpretation are hardware-sensitive. The module may be permanently pinned when nowayout is set.

## Test/build signals
Build requires PCI and watchdog miscdevice support. Hardware tests should verify BAR selection, shared IRQ handling, start/stop/ping timing, WDT500 vs WDT501 status mapping, temperature reads, error unwind after probe failures, and remove after active watchdog use.
