# Research: sources/linux/drivers/usb/c67x00/c67x00-drv.c

## Purpose
This file provides the platform-driver and common interrupt infrastructure for Cypress C67X00 USB controllers. It maps the Host Port Interface, initializes the low-level layer, resets the chip, creates per-SIE subdrivers, and dispatches controller interrupts.

## Important APIs and Data Structures
The implementation uses `struct c67x00_device`, `struct c67x00_sie`, platform resources, and `struct c67x00_platform_data`. `c67x00_probe_sie()` configures each SIE mode from platform data and starts host-mode SIEs with `c67x00_hcd_probe()`. `c67x00_irq()` reads HPI status, acknowledges low-level interrupts, fetches SIE messages, and calls each SIE's registered IRQ callback.

## Control Flow
Platform probe obtains memory and IRQ resources plus platform data, allocates controller state, reserves and maps MMIO, initializes HPI locking and register stride, calls low-level init/register setup, requests the IRQ, resets the device, probes each SIE, and stores driver data. Remove stops each SIE, releases low-level state, frees IRQ, unmaps MMIO, releases the memory region, and frees controller state. Interrupt handling loops up to a bounded count while HPI status remains pending.

## Dependencies
The file depends on platform device resources, Cypress platform data from `<linux/usb/c67x00.h>`, low-level HPI helpers in `c67x00-ll-hpi.c`, HCD entry points in `c67x00-hcd.c`, and internal definitions from `c67x00.h`.

## Integration Points
It registers platform driver `c67x00` and is the ownership root for SIE host-controller instances. SIE IRQ callbacks are installed by the HCD layer and invoked from this common interrupt handler.

## Risks
Only host and unused SIE modes are supported; other configurations log errors without starting a subdriver. Interrupt handling is bounded and warns if status remains pending. Probe uses manual resource management, so error labels must remain correct. Missing or wrong platform data prevents binding.

## Test and Build Signals
Build coverage requires platform bus and USB C67x00 support. Runtime signals include successful MMIO mapping with the configured HPI stride, reset acknowledgement, SIE host HCD creation, interrupt dispatch to SIE callbacks, and clean removal with active USB devices detached.
