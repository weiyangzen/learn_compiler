# Research: sources/linux/drivers/net/dsa/xrs700x/Kconfig

## Purpose

This Kconfig file defines build-time options for the Arrow SpeedChips XRS7003/XRS7004 DSA driver family. It separates the common switch core from I2C and MDIO transport frontends and selects required tagging/regmap support.

## Important APIs/Data Structures

- `config NET_DSA_XRS700X` is the common tristate core option. It depends on `NET_DSA`, selects `NET_DSA_TAG_XRS700X`, and selects `REGMAP`.
- `config NET_DSA_XRS700X_I2C` enables the I2C transport frontend. It depends on `NET_DSA && I2C`, selects the common core, and selects `REGMAP_I2C`.
- `config NET_DSA_XRS700X_MDIO` enables the MDIO transport frontend. It depends on `NET_DSA` and selects the common core.

## Control Flow

- A user-visible I2C or MDIO option selects the hidden/common `NET_DSA_XRS700X` core.
- The common core option pulls in the XRS700x DSA tag protocol support required by the switch.
- The I2C frontend additionally pulls in regmap I2C support for its custom regmap bus.

## Dependencies

- Depends on the Linux DSA subsystem.
- I2C mode depends on the Linux I2C subsystem.
- Selects regmap because the core uses regmap and regmap fields for register access.
- Selects the XRS700x tagging driver because the DSA switch ops return `DSA_TAG_PROTO_XRS700X`.

## Integration Points

- `Makefile` uses these symbols to build `xrs700x.o`, `xrs700x_i2c.o`, and `xrs700x_mdio.o`.
- Device-tree compatible matches in transport drivers require the relevant transport symbol to be enabled.
- The common core can be built as a module selected by one or both transport modules.

## Risks

- The common `NET_DSA_XRS700X` option is tristate but not user-named here, so transport selections must keep module dependencies coherent.
- Missing `NET_DSA_TAG_XRS700X` selection would make the driver probe but fail traffic tagging integration.
- I2C builds require both generic regmap and `REGMAP_I2C`; the file selects both through core and frontend symbols.

## Test/Build Signals

- Build signal: enabling I2C should build both `xrs700x.o` and `xrs700x_i2c.o`.
- Build signal: enabling MDIO should build both `xrs700x.o` and `xrs700x_mdio.o`.
- Dependency signal: options should be unavailable or unselected when `NET_DSA` is disabled.
- Runtime signal: DSA tag protocol support should be present whenever the common XRS700x core is built.

