# Research: sources/linux/drivers/watchdog/ib700wdt.c

## Purpose
This file implements a legacy miscdevice watchdog driver for the IB700 single-board computer. The hardware is controlled through fixed I/O ports for start and stop.

## Important APIs/data structures
Global state tracks the platform device, open bit, spinlock, expected magic close, timeout, and nowayout. Hardware helpers are `ibwdt_ping`, `ibwdt_disable`, and `ibwdt_set_heartbeat`. File operations implement write, ioctl, open, and release.

## Control flow
Module init creates a simple platform device and probes the driver. Probe reserves the fixed start and stop I/O ports, validates the timeout, and registers `/dev/watchdog`. Open enforces single-open, optionally pins the module for nowayout, and starts the watchdog. Write scans for magic close `V` and pings. Ioctl supports support/status, set options, keepalive, and set/get timeout. Release disables only after magic close, otherwise it pings and leaves the watchdog running. Shutdown disables the watchdog on soft shutdown.

## Dependencies
The driver depends on fixed x86 I/O-port access, platform device scaffolding, miscdevice watchdog ABI, user-copy helpers, spinlocks, and module parameters.

## Integration points
It registers directly on `WATCHDOG_MINOR` rather than watchdog core. The timeout table is encoded as `15 - ((timeout + 1) / 2)` for values from 0 to 30 seconds.

## Risks
Timeout value zero is accepted by the module parameter range and maps to the shortest hardware level. Fixed ports can conflict with unrelated hardware. Legacy miscdevice behavior lacks watchdog-core software heartbeat and automatic policy helpers.

## Test/build signals
Build requires I/O-port and miscdevice support. Runtime testing should cover I/O region conflicts, timeout encoding across 0-30 seconds, magic close, unexpected close, ioctl setoptions, and platform shutdown disable.
