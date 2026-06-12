# Research: sources/linux/drivers/hid/intel-thc-hid/intel-quickspi/pci-quickspi.c

## Purpose
Implements the PCI driver for Intel THC QuickSPI devices, including ACPI discovery, THC SPI configuration, IRQ handling, DMA setup, HID registration, recovery, and power management.

## Important APIs/data structures
Defines platform packet-size data for MTL/LNL/PTL/ARL/NVL, ACPI GUIDs, Wake-on-Touch GPIO mapping, PCI ID table, PM ops, and `quickspi_driver`. Internal APIs include ACPI property lookup, `quickspi_get_acpi_resources()`, IRQ top/thread handlers, `try_recover()`, device init/deinit, DMA init/deinit, report buffer allocation, probe/remove/shutdown, and PM callbacks. Uses `struct quickspi_device`.

## Control flow
Probe enables PCI, maps BAR0, configures DMA mask and IRQ, initializes THC in SPI mode from ACPI, requests threaded IRQ, resets the touch device, allocates buffers, configures DMA, reads report descriptor, registers HID, marks enabled, and enables runtime PM. IRQ top half disables interrupts; threaded handler resumes PM, processes fatal/TXN errors, handles non-DMA reset/command interrupts, drains RXDMA2 input packets, re-enables interrupts, and attempts reset/DMA recovery on errors. PM paths quiesce interrupts, unconfigure/reconfigure DMA, reselect SPI port, reconfigure SPI addresses/opcodes, reset after hibernate, and toggle LTR/power state.

## Dependencies
Depends on Linux PCI, ACPI, DMA, IRQ, GPIO, PM runtime, base THC device/hardware/Wake-on-Touch APIs, and local QuickSPI HID/protocol helpers.

## Integration points
Registers for THC SPI PCI IDs and imports `INTEL_THC`. Uses protocol code for reset/descriptors/reports and HID code to expose devices to HID core.

## Risks
ACPI buffer properties are copied into integer fields through a generic helper and assume expected buffer length/layout. Device state and completion booleans are shared between IRQ and synchronous protocol waits without explicit locking. Shutdown contains duplicate comments. Probe error paths do not explicitly free IRQ vectors in this file.

## Test/build signals
Build validates THC API usage and PCI IDs. Runtime signals include successful reset, device/report descriptor retrieval, HID registration, RXDMA data processing, runtime PM LTR switching, and suspend/resume/restore success.
