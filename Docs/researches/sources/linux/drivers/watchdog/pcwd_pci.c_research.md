# Research: sources/linux/drivers/watchdog/pcwd_pci.c

## Purpose
This file implements the legacy PCI Berkshire PCI-PC Watchdog driver. It binds a QuickLogic PCI watchdog card, provides `/dev/watchdog`, optionally exposes `/dev/temperature`, supports firmware/status/time-left commands, and handles reboot notifier shutdown.

## Important APIs/data structures
`pcipcwd_private` stores temperature support, boot status, I/O base, I/O lock, and PCI device pointer. `send_command()` is the core command protocol using data ports 4/5 and command port 6 with `WD_PCI_WRSP` polling. `pcipcwd_fops` and `pcipcwd_temp_fops` implement miscdevices. `pcipcwd_driver` is the PCI driver with a QuickLogic/vendor device table.

## Control flow
PCI probe enforces one-card support, enables the PCI device, reserves BAR regions, records boot status, clears trip/reset indicators, stops the card, detects temperature support, reads firmware and option switches, selects heartbeat from module parameter or DIP switches, registers a reboot notifier, registers optional temperature miscdevice, and registers `/dev/watchdog`. Open starts the card and keepalives. Write scans for magic `V` and triggers keepalive. Ioctls handle support/status/bootstatus/temp/set-options/keepalive/set-timeout/get-timeout/get-timeleft. Remove stops unless nowayout, deregisters devices/notifier, releases PCI regions, and disables the PCI function.

## Dependencies
The driver depends on PCI, I/O port access, miscdevice registration, reboot notifiers, watchdog ioctl constants, spinlocks, module parameters, and uaccess.

## Integration points
It binds through the PCI ID table and exposes legacy miscdevices instead of watchdog core. Firmware command support integrates with hardware timeout, temperature, and reset-count features.

## Risks
Global state and `WATCHDOG_MINOR` limit support to one card. Command responses are polled with millisecond delays and can fail silently for some paths. Temperature panic calls `panic()` during status reads. Remove stops only when not nowayout, so hardware may continue after driver unload.

## Test/build signals
Build signals include PCI and miscdevice support. Runtime signals include successful PCI enable and BAR reservation, firmware/version logging, command response timing, heartbeat set/readback, optional temperature reads, time-left ioctl, and reboot notifier stopping the card on halt/down.
