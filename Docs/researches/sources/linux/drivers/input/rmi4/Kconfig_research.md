# Research: sources/linux/drivers/input/rmi4/Kconfig

## Purpose

This Kconfig file defines configuration options for Synaptics RMI4 core support, physical transports, and individual RMI function drivers.

## Important APIs/Data Structures

- `config RMI4_CORE` gates the RMI4 bus, core driver, and function infrastructure.
- Transport options include `RMI4_I2C`, `RMI4_SPI`, and `RMI4_SMB`.
- Function options include `RMI4_F03`, `RMI4_F03_SERIO`, `RMI4_2D_SENSOR`, `RMI4_F11`, `RMI4_F12`, `RMI4_F1A`, `RMI4_F21`, `RMI4_F30`, `RMI4_F34`, `RMI4_F3A`, `RMI4_F54`, and `RMI4_F55`.
- Dependencies and selects connect function drivers to input, serio, firmware update, and 2D sensor helpers.

## Control Flow

- Kconfig evaluation first enables or disables the whole menu through `RMI4_CORE`.
- When core is enabled, users can select physical buses and function drivers that are then consumed by the RMI4 Makefile.
- Several function options select shared helpers, so enabling F11 or F12 can also enable the 2D sensor support code.

## Dependencies

- Depends on the kernel input subsystem and transport subsystems such as I2C, SPI, and SMBus/PS/2 companion support.
- Some function drivers depend on or select other framework pieces; for example F03 serio support requires the F03 function and serio support.
- Build products are defined in the companion `Makefile`.

## Integration Points

- Controls whether Synaptics PS/2 InterTouch can hand devices to `rmi4_smbus` when `CONFIG_RMI4_SMB` is enabled.
- Controls which RMI function handlers are compiled into `rmi_core.o`.
- Exposes menu entries and help text for kernel configurators.

## Risks

- Missing selects can compile a function driver without required shared helpers.
- Transport options can be enabled without the matching hardware path, producing unused modules but not necessarily runtime support.
- Disabling a function such as F11/F12 can make a physically detected RMI device incomplete even when the bus probes.

## Test/Build Signals

- Build signal: selected symbols produce the expected objects in `drivers/input/rmi4/Makefile`.
- Configuration signal: enabling `RMI4_CORE` exposes transport and function choices.
- Runtime signal: an RMI physical device can only enumerate usable functions for handlers selected here.
