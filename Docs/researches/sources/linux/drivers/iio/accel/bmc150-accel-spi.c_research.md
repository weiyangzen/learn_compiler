# Research: sources/linux/drivers/iio/accel/bmc150-accel-spi.c

## Purpose

This is the SPI transport wrapper for the shared BMC150 accelerometer core. It binds SPI/ACPI device IDs, creates a SPI regmap, and delegates all sensor behavior to `bmc150-accel-core.c`.

## Important APIs/Data Structures

The main callbacks are `bmc150_accel_probe()` and `bmc150_accel_remove()`. `bmc150_accel_id[]` maps SPI device names to optional `enum bmc150_type` hints, including `bmc156_accel`. `bmc150_accel_acpi_match[]` lists ACPI IDs that may bind through SPI. The SPI driver uses exported `bmc150_regmap_conf`, `bmc150_accel_core_probe()`, `bmc150_accel_core_remove()`, and `bmc150_accel_pm_ops`.

## Control Flow

Probe initializes a regmap with `devm_regmap_init_spi()`. If a SPI ID is present, it extracts the logical device name and type hint. It then calls the shared core with the SPI IRQ and `block_supported` forced true, because SPI regmap raw reads can support the core FIFO path. Remove simply invokes the core remove routine.

## Dependencies

The wrapper depends on Linux SPI, regmap SPI support, ACPI/module matching, and the BMC150 core namespace. It has no direct IIO logic beyond delegating to the core.

## Integration Points

It registers as `bmc150_accel_spi` and imports namespace `IIO_BMC150`. System and runtime PM are supplied by the shared `bmc150_accel_pm_ops` through the SPI driver's `.driver.pm` field. Userspace-visible IIO channels, events, triggers, FIFO, and raw reads are all owned by the core.

## Risks

The file assumes SPI block transfers are suitable for FIFO mode; bus quirks would surface in the core FIFO path. Device identity hints from the SPI ID table may be less authoritative than chip-ID detection, so the core still validates hardware. Removal ordering is simple, but any future SPI-local allocation would need to remain consistent with the core-owned lifecycle.

## Test/Build Signals

Build requires SPI, regmap, and the BMC150 core module. Runtime signals are successful SPI probe, chip-ID detection in the core, raw axis reads, interrupt-triggered capture, FIFO capture if IRQs are wired, and clean module remove.
