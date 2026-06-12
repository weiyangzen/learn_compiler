# Research: sources/linux/drivers/media/pci/mgb4/mgb4_core.h

## Purpose
`mgb4_core.h` defines the shared MGB4 device model, constants, module-type predicates, and DMA channel wrapper used across the driver.

## Important APIs/Data Structures
Important definitions include `MGB4_HW_FREQ`, `MGB4_VIN_DEVICES`, `MGB4_VOUT_DEVICES`, module predicates such as `MGB4_IS_GMSL3`, `MGB4_IS_FPDL3`, and `MGB4_HAS_VOUT`, `struct mgb4_dma_channel`, and `struct mgb4_dev`. `mgb4_dev` owns PCI/platform devices, VIN/VOUT children, DMA channels, register maps, I2C/SPI/flash state, trigger/hwmon/debugfs state, module version, and serial number.

## Control Flow
The header defines state consumed through probe, video device creation, DMA transfer, sysfs access, and teardown. Module predicates steer whether VOUT devices are created and which serializer/deserializer sysfs attributes are exposed.

## Dependencies
It depends on SPI flash, MTD partitions, mutex, DMAengine, and local register mapping definitions.

## Integration Points
All MGB4 components share `struct mgb4_dev`, making this header the integration contract between core, DMA, I2C, VIN, VOUT, sysfs, CMT, and trigger code.

## Risks
Module type is encoded in high nibbles of `module_version`; predicate changes can affect device creation and sysfs exposure globally.

## Test/Build Signals
Compile-time signal is successful inclusion by all MGB4 objects. Runtime signal is coherent shared state across probe, sysfs, video streaming, and removal.
