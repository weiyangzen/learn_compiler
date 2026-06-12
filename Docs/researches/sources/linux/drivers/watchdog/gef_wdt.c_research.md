# Research: sources/linux/drivers/watchdog/gef_wdt.c

## Purpose
This file implements a legacy `/dev/watchdog` miscdevice interface for GE FPGA watchdog hardware. It controls a big-endian watchdog configuration register through Open Firmware platform discovery.

## Important APIs/data structures
Global state stores watchdog flags, status, mapped register pointer, timeout/count, bus clock, magic-close expectation, and spinlock. `gef_wdt_toggle_wdc` performs the required two-step writes to enable, disable, or service the watchdog. File operations implement write, ioctl, open, and release.

## Control flow
Probe obtains the bus clock using `fsl_get_sys_freq` with a fallback, maps the register via `of_iomap`, computes an initial timeout, disables any running watchdog, and registers the miscdevice. Open enforces single-open and enables the watchdog. Write scans for magic close and services the watchdog. Ioctl handles support/status, set options, keepalive, and set/get timeout. Release disables only after magic close; otherwise it services and leaves the watchdog running. Remove deregisters, disables, and unmaps.

## Dependencies
The driver depends on OF platform matching `gef,fpga-wdt`, big-endian MMIO accessors, Freescale SoC frequency helper, miscdevice ABI, watchdog ioctl constants, and user-copy helpers.

## Integration points
It uses `WATCHDOG_MINOR` directly rather than watchdog core. The timeout counter is derived from bus clock and stored as the upper 24 bits expected by hardware.

## Risks
Only one watchdog is supported despite comments noting hardware may have two. Bus frequency unit assumptions affect timeout calculation. Because this is a global singleton miscdevice, multiple matching devices would conflict.

## Test/build signals
Build requires OF and Freescale SoC helper availability. Runtime testing should verify register endianness, enable/disable toggling sequence, timeout clamping, magic close behavior, and platform remove cleanup.
