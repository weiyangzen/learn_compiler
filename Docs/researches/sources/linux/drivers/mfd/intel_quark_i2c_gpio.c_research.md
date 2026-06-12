# Research: sources/linux/drivers/mfd/intel_quark_i2c_gpio.c

## Purpose
This PCI MFD driver splits the Intel Quark combined I2C/GPIO PCI function into separate DesignWare I2C and DW APB GPIO child devices.

## Important APIs/Data Structures
`struct intel_quark_mfd` stores the fixed I2C clock and clkdev lookup. Static resources for I2C and GPIO are filled from BAR0, BAR1, and the single PCI IRQ. Software nodes provide I2C speed properties and GPIO port metadata. The DMI table selects standard or fast I2C mode for known boards.

## Control Flow
Probe enables the PCI device, allocates state, registers a 33 MHz fixed I2C clock, enables bus mastering, allocates one IRQ vector, fills I2C resources and DMI-selected software node, registers GPIO software nodes, and adds both MFD cells. Remove reverses child devices, software nodes, IRQ vectors, and clock registration.

## Dependencies
It depends on PCI, MFD core, clk provider/clkdev, DMI matching, software nodes, and I2C timing constants.

## Integration Points
The children are named `i2c_designware` and `gpio-dwapb`. ACPI child matching uses `_ADR` values 1 for I2C and 0 for GPIO.

## Risks
The static cell/resource arrays are modified at runtime, so this driver assumes one device instance. Software-node group registration for GPIO must be unwound exactly on errors and remove.

## Test/Build Signals
Runtime signals include PCI ID `0x0934` matching, fixed clock lookup for `i2c_designware.0`, two child devices, and board-specific I2C `clock-frequency` properties.
