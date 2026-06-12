# Research: sources/linux/drivers/i2c/busses/i2c-pasemi-pci.c

## Purpose
`i2c-pasemi-pci.c` is the PCI frontend for the shared PA Semi PWRficient SMBus/I2C core. It binds the PA Semi SMBus PCI device, maps its I/O resource, sets clock and revision defaults, and delegates adapter setup to `pasemi_i2c_common_probe()`.

## Important APIs/Data Structures
The file uses `struct pasemi_smbus` from `i2c-pasemi-core.h` and defines `pasemi_smb_pci_probe()`, the PCI ID table, and `struct pci_driver pasemi_smb_pci_driver`. Clock divider constants select 100 kHz and 400 kHz values, though the PCI probe uses the 100 kHz divider.

## Control Flow
PCI probe first verifies BAR 0 is an I/O resource, allocates `struct pasemi_smbus`, records the parent device, reads BAR base and length, sets `clk_div` to the 100 kHz divider, marks `hw_rev` as `PASEMI_HW_REV_PCI`, requests the I/O region, maps it with `pcim_iomap()`, sets the adapter class to hardware monitoring, calls the shared common probe, and stores driver data on success. Device-managed resources handle cleanup; the PCI driver has no explicit remove callback.

## Dependencies
The frontend depends on PCI, I/O resource management, managed allocation/mapping helpers, the I2C core for adapter class definitions, and the shared PA Semi core.

## Integration Points
The PCI ID table matches vendor/device `0x1959:0xa003`. The adapter setup, transfer algorithm, and hardware reset are all supplied by the common core. The frontend sets `I2C_CLASS_HWMON`, reflecting the likely hardware-monitoring SMBus use case.

## Risks
Probe requires an I/O BAR; memory BAR variants would be rejected. The driver always selects 100 kHz despite defining a 400 kHz divider. It does not enable IRQ mode, so common-core IRQ handling is unused through this frontend. There is no explicit `pci_enable_device()` call in this file, so it relies on the surrounding PCI/resource assumptions used by this legacy driver.

## Test/Build Signals
Build with PCI and PA Semi core support. Runtime validation includes matching the PCI ID, successful region request and `pcim_iomap()`, common adapter registration, hardware-monitoring class visibility, and functional SMBus/I2C transfers through the shared polling path.
