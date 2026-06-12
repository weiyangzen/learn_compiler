# Research: sources/linux/drivers/hid/intel-thc-hid/intel-quicki2c/pci-quicki2c.c

## Purpose
Implements the PCI driver for Intel THC QuickI2C devices, including ACPI parameter discovery, THC I2C configuration, IRQ handling, DMA setup, HID enumeration, and system/runtime power management.

## Important APIs/data structures
Defines platform data `ptl_ddata` and `nvl_ddata`, ACPI GUIDs, Wake-on-Touch GPIO mapping, PCI ID table, PM ops, and `quicki2c_driver`. Internal APIs cover ACPI `_DSM`/DSD reads, `quicki2c_get_acpi_resources()`, IRQ handlers, `try_recover()`, input report handling, device init/deinit, DMA advanced feature enable/disable, DMA init/deinit, buffer allocation, probe/remove/shutdown, and PM callbacks. Uses `struct quicki2c_device`.

## Control flow
Probe enables PCI, maps BAR0, sets DMA mask, allocates IRQ vector, initializes THC/I2C from ACPI, requests threaded IRQ, reads HIDI2C descriptor, allocates buffers, configures DMA, powers and resets the device, reads report descriptor, registers HID, then enables runtime PM. IRQ top half disables THC interrupts; threaded handler resumes runtime PM, handles fatal/TXN/unknown errors, drains RXDMA2 reports, re-enables interrupts, and recovers DMA on errors. PM paths quiesce interrupts, save/restore I2C registers, unconfigure/reconfigure DMA, and toggle device power depending on wake capability.

## Dependencies
Depends on Linux PCI, ACPI, DMA, IRQ, GPIO, PM runtime, base THC APIs (`intel-thc-dev.h`, `intel-thc-hw.h`, `intel-thc-wot.h`), and local QuickI2C HID/protocol helpers.

## Integration points
Registers as a PCI driver for THC I2C device IDs. Calls local protocol functions to enumerate HIDI2C and local HID functions to expose HID core devices. Uses base THC DMA/interrupt/LTR/Wake-on-Touch services.

## Risks
ACPI buffer reads copy firmware-provided lengths into fixed structs without explicit length validation in the helper. Probe error paths after IRQ allocation go to `disable_pci_device` but do not explicitly free vectors in this file. Documentation comments contain duplicate `mem_addr` and duplicate remove heading. Recovery only reconfigures DMA, not a full device reset.

## Test/build signals
Build validates THC namespace imports and HIDI2C structures. Runtime signals include PCI probe success, descriptor/report descriptor reads, HID registration, RXDMA reports reaching HID, runtime PM LTR mode changes, and successful suspend/resume/hibernate cycles.
