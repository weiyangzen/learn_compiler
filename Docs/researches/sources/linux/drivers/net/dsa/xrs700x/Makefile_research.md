# Research: sources/linux/drivers/net/dsa/xrs700x/Makefile

## Purpose

This Makefile connects the XRS700x Kconfig symbols to object files. It builds the common DSA core and optional I2C/MDIO transport frontends according to the selected configuration.

## Important APIs/Data Structures

- `obj-$(CONFIG_NET_DSA_XRS700X) += xrs700x.o` builds the common switch core.
- `obj-$(CONFIG_NET_DSA_XRS700X_I2C) += xrs700x_i2c.o` builds the I2C transport frontend.
- `obj-$(CONFIG_NET_DSA_XRS700X_MDIO) += xrs700x_mdio.o` builds the MDIO transport frontend.

## Control Flow

- Kbuild expands each `obj-$()` assignment based on whether the corresponding symbol is built-in, modular, or disabled.
- Transport objects depend on the core symbol through Kconfig `select`, so enabling a bus frontend also includes the common implementation.
- The file does not define composite modules; each listed source compiles into its corresponding object/module unit.

## Dependencies

- Depends on symbols declared in `Kconfig`.
- Depends on source files in the same directory: `xrs700x.c`, `xrs700x_i2c.c`, and `xrs700x_mdio.c`.
- The common object exports symbols consumed by transport objects.

## Integration Points

- Kernel build system uses this file when descending into `drivers/net/dsa/xrs700x`.
- Kconfig controls whether the objects are built in or as modules.
- I2C and MDIO frontends share the common exported allocation/register/remove/shutdown helpers from `xrs700x.o`.

## Risks

- If a transport is built without the common object due to Kconfig mismatch, exported core symbols would be unresolved.
- Adding a new transport requires updates here and in Kconfig; changing only one would create a configuration gap.
- Because objects are independent, module load ordering must be handled by normal symbol/module dependency resolution.

## Test/Build Signals

- Build signal: `CONFIG_NET_DSA_XRS700X=m` should produce `xrs700x.ko`.
- Build signal: `CONFIG_NET_DSA_XRS700X_I2C=m` should produce `xrs700x_i2c.ko` and require the core module.
- Build signal: enabling MDIO should compile the MDIO frontend object as specified.

