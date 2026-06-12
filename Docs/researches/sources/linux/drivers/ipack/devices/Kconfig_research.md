# Research: sources/linux/drivers/ipack/devices/Kconfig

## Purpose
This Kconfig file defines the IndustryPack IP-OCTAL serial-device driver option.

## Important APIs/data structures
The key symbol is `SERIAL_IPOCTAL`, a tristate option named "IndustryPack IP-OCTAL uart support". It depends on `IPACK_BUS` and `TTY`, and defaults to disabled.

## Control flow
When the IndustryPack bus and TTY layer are enabled, this option becomes available. Its selected value controls compilation of the IPOCTAL driver.

## Dependencies
Direct dependencies are the IPack bus core and the Linux TTY subsystem. The driver also uses interrupt and serial/termios APIs, but those are represented through the TTY-capable kernel configuration.

## Integration points
`CONFIG_SERIAL_IPOCTAL` feeds `drivers/ipack/devices/Makefile`, which builds `ipoctal.o`. At runtime that object registers an IPack driver and TTY driver.

## Risks
The option is opt-in and does not select TTY itself; misconfigured kernels without TTY support cannot expose the driver. The symbol name places the driver in serial support while the file lives under IPack.

## Test/build signals
`CONFIG_SERIAL_IPOCTAL=m` should produce an `ipoctal` module. Enabling the symbol should require both `CONFIG_IPACK_BUS` and TTY support in configuration.
