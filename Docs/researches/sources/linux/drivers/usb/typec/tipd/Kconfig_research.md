# Research: sources/linux/drivers/usb/typec/tipd/Kconfig

## Purpose
This Kconfig fragment declares the build-time option for the TI TPS6598x USB Power Delivery controller driver. It exposes `CONFIG_TYPEC_TPS6598X` as a tristate option so the driver can be built in, built as a module, or omitted.

## Important APIs/data structures
The file defines one symbol:

- `TYPEC_TPS6598X`: a tristate entry labeled "TI TPS6598x USB Power Delivery controller driver".

The symbol has direct Kconfig relationships:

- `depends on I2C`, because the controller driver is I2C-attached.
- `select POWER_SUPPLY`, because the driver integrates with the power-supply subsystem.
- `select REGMAP_I2C`, because the implementation uses regmap over I2C.
- `select USB_ROLE_SWITCH`, because the controller participates in USB role switching.

The help text states that the option covers TI TPS65982 and TPS65983 USB Power Delivery controllers and that a modular build produces `tps6598x.ko`.

## Control flow
Kconfig evaluates this fragment when the USB Type-C TIPD directory is included by its parent Kconfig. If `I2C` is unavailable, the prompt is not selectable. If a user or defconfig enables `TYPEC_TPS6598X`, Kconfig also selects `POWER_SUPPLY`, `REGMAP_I2C`, and `USB_ROLE_SWITCH`.

The selected tristate value is later consumed by the local Makefile through `obj-$(CONFIG_TYPEC_TPS6598X) += tps6598x.o`.

## Dependencies
The only explicit dependency is `I2C`. The selected subsystems are required by the implementation selected in the paired Makefile. This file does not declare direct dependencies on TCPM or the generic Type-C class, which means those dependencies must be satisfied by surrounding Type-C configuration context or by dependencies in related Kconfig files outside this listed subset.

## Integration points
The Kconfig symbol is the configuration bridge from kernel configuration to the TIPD build rules. It controls whether the `tps6598x` composite object is built and whether its required helper subsystems are pulled into the configuration.

It also defines user-facing discoverability for the driver by naming the supported controller family and module name.

## Risks
Because `select` forces symbols on, this option can enable `POWER_SUPPLY`, `REGMAP_I2C`, and `USB_ROLE_SWITCH` even if a configuration author did not choose them directly. That is normal for leaf drivers, but incorrect use would hide missing dependency constraints.

The help text names TPS65982 and TPS65983 specifically. If the source implementation supports additional compatible chips, this prompt may under-document the hardware coverage.

The file depends on the paired Makefile using the same symbol. A symbol rename or Makefile mismatch would make the prompt ineffective.

## Test/build signals
Configuration signals include `CONFIG_TYPEC_TPS6598X=y` producing a built-in driver and `CONFIG_TYPEC_TPS6598X=m` producing the `tps6598x.ko` module. Kconfig output should also show `POWER_SUPPLY`, `REGMAP_I2C`, and `USB_ROLE_SWITCH` enabled when this driver is selected.

Build signals include the local Makefile adding `tps6598x.o` only when this symbol is enabled and no unresolved references to I2C, regmap-I2C, power-supply, or USB role-switch APIs.

