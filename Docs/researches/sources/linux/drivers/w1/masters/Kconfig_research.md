# Research: sources/linux/drivers/w1/masters/Kconfig

## Purpose
This Kconfig file defines selectable 1-Wire bus master drivers. These options let a configured W1 core bind to hardware bridges implemented over AMD AXI IP, Matrox PCI GPIO, DS2490 USB, DS2482 I2C, MXC, GPIO, OMAP HDQ, SGI ASIC, or UART.

## Important APIs/data structures
The file creates a `menu "1-wire Bus Masters"` and defines tristate symbols: `W1_MASTER_AMD_AXI`, `W1_MASTER_MATROX`, `W1_MASTER_DS2490`, `W1_MASTER_DS2482`, `W1_MASTER_MXC`, `W1_MASTER_GPIO`, `HDQ_MASTER_OMAP`, `W1_MASTER_SGI`, and `W1_MASTER_UART`.

## Control flow
Each symbol controls the build of one driver object in `masters/Makefile`. Dependencies constrain visibility or buildability: Matrox requires `PCI`, DS2490 requires `USB`, DS2482 requires `I2C`, MXC and OMAP allow their architecture or `COMPILE_TEST`, GPIO requires `GPIOLIB` or `COMPILE_TEST`, and UART requires `SERIAL_DEV_BUS`.

## Dependencies
The menu itself is sourced only when top-level `W1` is enabled. Individual options depend on the bus or architecture frameworks needed by their drivers.

## Integration points
`sources/linux/drivers/w1/masters/Makefile` maps these config symbols directly to driver object files. The listed C files in this work item correspond to several of these options: AMD AXI, DS2482, DS2490, Matrox, MXC, OMAP HDQ, and SGI.

## Risks
The dependencies are build-time guards, not runtime probing guarantees. Several options can be built as modules, so module names in help text should stay aligned with Makefile object names. Architecture-specific drivers with `COMPILE_TEST` can build on non-target platforms but may not be runtime meaningful.

## Test/build signals
Kconfig tests should confirm each option appears only when dependencies are satisfied. Build tests should compile each selected object named by `masters/Makefile`, including module builds for the tristate drivers.
