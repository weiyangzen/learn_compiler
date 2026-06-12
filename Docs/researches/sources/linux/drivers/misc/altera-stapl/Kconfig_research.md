# Research: sources/linux/drivers/misc/altera-stapl/Kconfig

## Purpose
Adds the kernel configuration entry for the Altera FPGA firmware download module that executes STAPL/Jam bytecode over JTAG.

## Important APIs/Data Structures
Defines `CONFIG_ALTERA_STAPL` as a tristate option. The visible prompt depends on `I2C`; when I2C is absent, a comment explains that the module requires I2C.

## Control Flow
Kconfig selection controls whether the `altera-stapl` object is built. There is no runtime control flow in this file.

## Dependencies
The module depends on `I2C`. Optional LPT support is handled separately in the Makefile through `CONFIG_HAS_IOPORT`.

## Integration Points
This option feeds `drivers/misc/altera-stapl/Makefile`, which builds `altera-jtag.o`, `altera-comp.o`, and `altera.o` when enabled. Kernel users that call `altera_init()` need this option available.

## Risks
The help text is minimal and does not describe firmware format or board-level JTAG callback requirements. If a platform lacks I2C, the module cannot be selected even if a non-I2C JTAG callback exists.

## Test/Build Signals
Expected build signal is `CONFIG_ALTERA_STAPL=m` or `y` producing `altera-stapl.o`. Configuration tests should verify the option disappears behind the dependency and that the explanatory comment appears when `I2C` is disabled.
