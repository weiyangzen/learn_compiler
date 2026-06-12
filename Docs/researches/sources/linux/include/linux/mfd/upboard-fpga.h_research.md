# Research: sources/linux/include/linux/mfd/upboard-fpga.h

## Purpose
This header defines the shared data model and register IDs for the UP Board CPLD/FPGA MFD driver.

## Important APIs/data structures
`UPBOARD_REGISTER_SIZE` declares 16-bit register width. `enum upboard_fpgareg` names platform ID, firmware ID, function enable, GPIO enable, and GPIO direction registers. `enum upboard_fpga_type` distinguishes UP and UP2 FPGA variants. `struct upboard_fpga_data` carries the type and regmap configuration. `struct upboard_fpga` stores device/regmap pointers, serial-control GPIO descriptors, firmware version, and variant data.

## Control flow
The header implies probe-time variant setup through `upboard_fpga_data`, GPIO descriptor acquisition for low-level FPGA access, regmap initialization, firmware readout, and MFD child use of enable/direction registers.

## Dependencies
It references `struct device`, `struct regmap`, `struct gpio_desc`, and `struct regmap_config`; including C files must include the relevant device, regmap, and GPIO headers.

## Integration points
GPIO, platform feature-enable, and MFD core code share the register enum and `struct upboard_fpga` state.

## Risks
GPIO descriptors represent the low-level access bus/control lines; mis-ordering reset, clear, strobe, data in, and data out can make all register access fail. Variant-specific regmap configuration must match register width and layout.

## Test/build signals
Build signals include users resolving forward-declared types through their includes. Runtime signals include valid platform/firmware IDs, successful regmap transactions, and correct function/GPIO enable and direction behavior.
