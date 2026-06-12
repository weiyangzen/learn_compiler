# Research: sources/linux/drivers/watchdog/eurotechwdt.c

## Purpose
This file implements a legacy miscdevice watchdog driver for Eurotech CPU-1220/1410/1420 boards using the SMSC FDC 37B782 Super I/O watchdog.

## Important APIs/data structures
Global state tracks open status, timeout, magic-close expectation, I/O base, IRQ, and event type. Register helpers lock/unlock the Super I/O chip and write indexed registers. File operations provide write, ioctl, open, and release on `/dev/watchdog`.

## Control flow
Module init requests the configured IRQ and I/O range, registers a reboot notifier, registers the watchdog miscdevice, unlocks/selects the Super I/O watchdog logical device, and logs configuration. Open enforces single-open and activates the timer. Writes optionally scan for magic close character `V` and reload the timer. Ioctls implement support/status, set options, keepalive, set/get timeout. Release disables the timer only after magic close; otherwise it pings and leaves the watchdog running. The IRQ handler logs timeout and calls `emergency_restart`.

## Dependencies
The driver depends on fixed I/O-port access, miscdevice/watchdog ioctl ABI, IRQ handling, reboot notifiers, user-copy helpers, and module parameters for board-specific configuration.

## Integration points
It registers `/dev/watchdog` directly through `WATCHDOG_MINOR`, not watchdog core. Module parameters `io`, `irq`, and `ev` are required because the board cannot be sanely probed.

## Risks
The driver frees the IRQ in exit even when `irq` is zero or request failed only through init unwind. Event type is string-compared and any non-`int` value selects reboot output. Hardware detection is absent, so wrong parameters can program unrelated Super I/O ports.

## Test/build signals
Build requires legacy miscdevice and I/O-port support. Runtime testing should cover module parameter combinations, magic close, ioctl timeout range 0-255, interrupt-triggered restart, reboot notifier disable, and init unwind paths.
