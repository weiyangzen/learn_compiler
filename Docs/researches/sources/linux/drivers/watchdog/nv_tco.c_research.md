# Research: sources/linux/drivers/watchdog/nv_tco.c

## Purpose
This file implements a legacy miscdevice TCO watchdog driver for NVIDIA nForce chipsets. It discovers supported SMBus PCI devices, derives the TCO I/O base, disables TCO SMI routing, clears the reboot-inhibit bit, and exposes `/dev/watchdog` ioctls.

## Important APIs/data structures
Global state tracks `tcobase`, `tco_lock`, open-state bit, magic-close flag, and the matched PCI device. `nv_tco_fops` implements write, ioctl, open, and release for the miscdevice. `tco_pci_tbl` lists supported NVIDIA SMBus PCI IDs for discovery and module aliases. Register access macros come from `nv_tco.h`.

## Control flow
Module init registers a platform driver and a synthetic platform device. Probe calls `nv_tco_getdevice()`, which scans PCI devices, reads the TCO base from config offset 0x64, reserves I/O regions, stops the timer, disables TCO SMI, and enables TCO reboot. Probe then reports previous reset status, clears status, validates heartbeat, registers `/dev/watchdog`, and stops the timer. Open keepalives and starts the timer. Write scans for magic `V` when not nowayout and reloads. Release stops only after magic close, otherwise keeps the watchdog alive. Cleanup stops when allowed, tries to restore reboot inhibit, deregisters the miscdevice, and releases I/O space.

## Dependencies
The driver depends on PCI config access, I/O port regions, platform synthetic device registration, miscdevice support, watchdog ioctl constants, spinlocks, and uaccess helpers.

## Integration points
Although it exports a PCI device table, it does not register a PCI driver to avoid binding the SMBus function. Instead it self-scans from a platform driver. Userspace integration is the legacy `/dev/watchdog` miscdevice interface.

## Risks
The self-scanning PCI approach can race conceptually with chipset ownership assumptions. Correct reset behavior depends on clearing SMI routing and setting `MCP51_SMBUS_SETUP_B_TCO_REBOOT`; failures leave the hardware unusable. Heartbeat conversion uses 0.6-second ticks and rejects values outside the chipset range. Cleanup attempts to unset reboot enable, which changes platform reset behavior after module unload.

## Test/build signals
Build signals include PCI, platform, miscdevice, and I/O-port APIs. Runtime signals include detecting a supported PCI ID, reserving TCO and SMI I/O regions, clearing SMI enable bits, successful misc registration, reset-status logging, and correct magic-close/nowayout behavior.
