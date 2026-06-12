# Research: sources/linux/drivers/i2c/busses/i2c-via.c

## Purpose
`i2c-via.c` provides a legacy bit-banged I2C adapter using GPIO-style pins in the VIA VT82C586B southbridge power-management I/O block.

## Important APIs/Data Structures
The driver uses global `pm_io_base`, a static `i2c_algo_bit_data`, and a static `i2c_adapter`. SCL/SDA are controlled by changing direction bits: low is output, high is input relying on external pullups.

## Control Flow
PCI probe allows only one host, reads the silicon revision to choose the base config register, derives `pm_io_base`, requests the I/O region, initializes direction/output state, attaches the PCI device as parent, and registers with `i2c_bit_add_bus()`. Remove unregisters and releases the I/O region.

## Dependencies
It depends on the PCI core, port I/O, `i2c-algo-bit`, and VIA PCI IDs. The design assumes legacy southbridge register layout and usable I2C pullups.

## Integration Points
PCI device `PCI_DEVICE_ID_VIA_82C586_3` binds `vt586b_smbus`. The I2C adapter is classed as `I2C_CLASS_HWMON`, so legacy hardware-monitor clients can scan it.

## Risks
The driver uses global state and supports only one host. Open-drain behavior is emulated through direction control, which can be electrically risky if board wiring differs. Region size is small and tied to macros based on `pm_io_base`.

## Test/Build Signals
Build requires PCI and I2C bit algorithm support. Runtime signals include refusal of a second host, I/O region conflicts, and successful creation of the `VIA i2c` adapter.
