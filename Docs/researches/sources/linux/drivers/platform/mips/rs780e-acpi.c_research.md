# Research: sources/linux/drivers/platform/mips/rs780e-acpi.c

## Purpose
This built-in platform driver programs the RS780E southbridge ACPI I/O decode and SCI/GPE registers for Loongson platforms using the `loongson,rs780e-acpi` device-tree binding.

## Important APIs/Data Structures
- `acpi_iobase` stores the requested ACPI I/O window start address.
- `pmio_write_index()` and `pmio_read_index()` access indexed PM registers through ports `0xCD6/0xCD7`.
- `pm2_iowrite()` and `pm2_ioread()` access the secondary PM index/data ports `0xCD0/0xCD1`.
- `acpi_registers_setup()` programs PM status/control/GPE bases, ACPI decode, SCI enable, GPM trigger polarity, and pull-downs.
- `rs780e_acpi_probe()` owns resource lookup and I/O region reservation.

## Control Flow
Probe fetches an `IORESOURCE_IO` resource, reserves it with `request_region()`, stores the start as `acpi_iobase`, then runs register setup followed by status clearing. Register setup writes the ACPI base addresses into southbridge PM config registers, enables ACPI decode and SCI generation, configures GPM3/GPM9 for SCI output, and sets pull-down behavior. `builtin_platform_driver()` registers the driver as built-in platform support.

## Dependencies
The file depends on port I/O accessors, platform device resources, device-tree matching, and the RS780E PM register map. It also assumes the ACPI I/O space is safe to reserve under the generic I/O resource allocator.

## Integration Points
The driver integrates through the platform bus and device tree. It prepares ACPI/SCI hardware state for later interrupt and power-management consumers but does not itself register an interrupt handler.

## Risks
The register programming is highly board-specific and uses many literal PM register offsets and bit positions. There is no remove path and the requested I/O region is not released, consistent with built-in early platform setup but unsuitable for dynamic reprobe. A wrong I/O resource can corrupt unrelated port space.

## Test/Build Signals
Build coverage requires platform device and OF support with port I/O available. Runtime signals include successful binding to `loongson,rs780e-acpi`, no `request_region()` failure, and working SCI/GPE behavior after boot.
