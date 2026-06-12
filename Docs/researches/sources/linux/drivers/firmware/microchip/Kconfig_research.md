# Research: sources/linux/drivers/firmware/microchip/Kconfig

## Purpose
Defines configuration for the Microchip PolarFire SoC auto-update FPGA reprogramming driver.

## Important APIs/data structures
Symbol `POLARFIRE_SOC_AUTO_UPDATE` is tristate, depends on `POLARFIRE_SOC_SYS_CTRL`, and selects `FW_LOADER` plus `FW_UPLOAD`.

## Control flow
Kconfig enables the firmware upload driver only when the PolarFire system controller driver is available.

## Dependencies
Depends on Microchip system-controller support and firmware upload framework.

## Integration points
Feeds the Microchip firmware Makefile and creates module `mpfs-auto-update` when built as module.

## Risks
Firmware upload support is selected automatically because the driver registers a `fw_upload` provider; missing system-controller support blocks it.

## Test/build signals
Build with `POLARFIRE_SOC_AUTO_UPDATE=y/m` and verify selected firmware loader symbols.
