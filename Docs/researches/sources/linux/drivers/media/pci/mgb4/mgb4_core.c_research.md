# Research: sources/linux/drivers/media/pci/mgb4/mgb4_core.c

## Purpose
`mgb4_core.c` is the main PCI driver for Digiteq MGB4 video grabber/output cards. It initializes PCIe, XDMA, register windows, SPI flash, I2C, sysfs, hwmon/debugfs, module detection, V4L2 VIN/VOUT devices, and trigger support.

## Important APIs/Data Structures
Key functions include `mgb4_probe`, `mgb4_remove`, `init_xdma`, `init_spi`, `init_i2c`, `get_module_version`, and `get_serial_number`. The PCI table binds Digiteq T100/T200 IDs. Shared state is `struct mgb4_dev` from `mgb4_core.h`.

## Control Flow
Probe allocates state, enables PCI, configures relaxed ordering/read request size, allocates MSI-X vectors, sets a 64-bit DMA mask, registers an XDMA platform device, requests DMA channels, maps video/CMT registers, creates SPI and I2C platform devices, registers PCI sysfs/hwmon/debugfs, reads flash serial, detects module type via I2C extender and FPGA firmware version, creates VIN devices, conditionally creates VOUT devices, and creates triggers. Removal unwinds these in reverse.

## Dependencies
It depends on PCI, DMAengine/XDMA, platform devices, Xilinx SPI/I2C platform drivers, MTD, hwmon, debugfs, V4L2 helper modules, and local MGB4 helpers.

## Integration Points
This file orchestrates every other MGB4 source file and exposes the driver to the PCI core through `module_pci_driver`.

## Risks
Probe intentionally succeeds without a valid module to allow flashing, so video devices may be absent despite a loaded driver. Resource unwind order is complex and sensitive to partial initialization.

## Test/Build Signals
Build requires XDMA, xiic-i2c, xilinx_spi, spi-nor, V4L2, and DMAengine symbols. Runtime signals include mapped register debugfs, MTD partitions, I2C adapter, VIN/VOUT nodes, and clean remove.
