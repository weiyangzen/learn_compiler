# Research: sources/linux/drivers/char/hpet.c

## Purpose
Implements the user-facing HPET character driver, ACPI-backed HPET discovery, timer allocation, interrupt handling, mmap exposure, and ioctl control for high-precision event timers.

## Important APIs/data structures
- `struct hpet_dev`: per-timer user-visible state, waitqueue, irq counters, flags, and assigned IRQs.
- `struct hpets`: per-HPET block state including MMIO base, physical address, tick frequency, calibration delta, and flex-array of timers.
- Key entry points: `hpet_alloc()`, `hpet_acpi_probe()`, `hpet_open()`, `hpet_read()`, `hpet_ioctl()`, `hpet_interrupt()`.
- User control helpers: `hpet_ioctl_common()`, `hpet_ioctl_ieon()`, `hpet_time_div()`.
- Registration objects: `hpet_misc`, `hpet_acpi_driver`, `hpet_table` sysctl.

## Control flow
- `hpet_init()` registers `/dev/hpet`, installs `dev/hpet/max-user-freq`, and registers the ACPI platform driver.
- ACPI probe walks `_CRS`, maps MMIO/IRQs into `struct hpet_data`, then hands them to `hpet_alloc()`.
- `hpet_alloc()` builds `struct hpets`, validates comparator count, enables the main counter, initializes per-timer objects, and calibrates write-latency compensation.
- `open()` grabs the first free timer, marks it busy, and ensures an IRQ route is selected.
- Ioctls set interrupt frequency, periodic mode, info queries, and interrupt enable/disable; `HPET_IE_ON` allocates the IRQ and programs comparator registers.
- Interrupts increment `hd_irqdata`, reschedule one-shot timers to behave like periodic streams, wake blocking readers, and send async `SIGIO`.

## Dependencies
- ACPI resource parsing, HPET MMIO register definitions, miscdevice/sysctl infrastructure, compat ioctl support, and architecture IRQ routing helpers.
- Optional `CONFIG_HPET_MMAP` support for direct counter mapping.

## Integration points
- Main user ABI is `/dev/hpet` with read/poll/ioctl/fasync/mmap operations.
- HPET blocks are discovered via ACPI `PNP0103`.
- Sysctl `dev/hpet/max-user-freq` constrains user-selected interrupt rates.

## Risks
- Shared-IRQ and comparator programming paths are subtle and highly timing-sensitive.
- Device allocation is global and first-come-first-served; reserved timers become invisible to user opens.
- Large parts of the code assume ACPI-described x86-style HPET hardware.
- Misprogrammed IRQ frequency or comparator mode can hang user applications waiting on interrupts.

## Test/build signals
- Build signal: `device_initcall(hpet_init)` rather than regular module init.
- Runtime signals: HPET enumeration logs MMIO address, IRQ list, comparator count, and counter frequency.
- Validation signals are successful ACPI probe, functioning `/dev/hpet` ioctls, and readable interrupt counts.
