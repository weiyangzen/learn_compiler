# Research: sources/linux/drivers/watchdog/rdc321x_wdt.c

## Purpose
This driver exposes the RDC321x watchdog as a classic `/dev/watchdog` miscdevice. The hardware watchdog is controlled through PCI configuration registers belonging to the RDC southbridge.

## Important APIs/Data Structures
- Global `rdc321x_wdt_device` stores timer/completion state, synthetic heartbeat counters, spinlock, southbridge `pci_dev`, and base config register.
- `RDC_WDT_*` bit definitions describe watchdog enable/reset/IRQ fields.
- `rdc321x_wdt_trigger()` is the kernel timer callback that periodically re-enables/pets the short hardware watchdog while userspace heartbeats remain fresh.
- `rdc321x_wdt_start()`, `stop()`, and `reset()` manage the emulated heartbeat.
- `rdc321x_wdt_fops` implements the miscdevice ABI.

## Control Flow
Probe requires platform data containing the southbridge PCI device and an IO resource named `wdt-reg`. It registers the miscdevice, initializes locking/completion/timer state, and resets the watchdog register. Opening only enforces single-open. Enabling through `WDIOC_SETOPTIONS` calls `rdc321x_wdt_start()`, which clears the hardware timer, enables watchdog mode, queues the kernel timer, and increments `running`. The timer callback decrements `ticks`, pets the hardware register, and either requeues itself or completes shutdown. Userspace writes and `WDIOC_KEEPALIVE` reset `ticks` to the configured default.

## Dependencies
- `linux/mfd/rdc321x.h` platform data, specifically `struct rdc321x_wdt_pdata`.
- PCI config-space access helpers.
- A platform IO resource named `wdt-reg`.
- Kernel timers and completions for the emulated longer timeout.

## Integration Points
This is a child platform device of RDC321x MFD/platform setup. It registers `/dev/watchdog` directly. The driver does not use watchdog core and offers a limited watchdog_info capability set: only `WDIOF_CARDRESET` is advertised.

## Risks
- `rdc321x_wdt_stop()` always returns `-EIO` after clearing running state, so `WDIOS_DISABLECARD` reports failure even though state is modified.
- The hardware is kept alive by a kernel timer; timer stalls or scheduling latency after userspace heartbeat expiry intentionally stop refreshes.
- `ticks` is a global module parameter/state variable, so the design is single-device only.
- There is no magic-close or nowayout support in this implementation.

## Test/Build Signals
Build requires PCI, platform-device support, and RDC321x MFD definitions. Runtime validation should exercise platform-data absence, missing resource handling, enable/disable ioctls, keepalive writes, timer completion during remove, and PCI config writes to the expected base register.
