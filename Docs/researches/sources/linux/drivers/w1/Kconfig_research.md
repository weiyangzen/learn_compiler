# Research: sources/linux/drivers/w1/Kconfig

## Purpose
This Kconfig file defines the top-level Dallas 1-Wire subsystem options. It enables the core `wire` module and gates access to master and slave driver menus.

## Important APIs/data structures
The top-level symbol is `W1`, a tristate "Dallas's 1-wire support" option depending on `HAS_IOMEM`. The subordinate option `W1_CON` is a bool for connector-based userspace communication and depends on `CONNECTOR`. The file sources `drivers/w1/masters/Kconfig` and `drivers/w1/slaves/Kconfig` only inside `if W1`.

## Control flow
Configuration begins with `menuconfig W1`. If disabled, no nested W1 master/slave configuration is visible. If enabled, `W1_CON` defaults to enabled when connector support exists, then the master and slave Kconfig files are included.

## Dependencies
The file depends on Kconfig infrastructure, `HAS_IOMEM`, and optional `CONNECTOR`. It also depends on the existence of the masters and slaves Kconfig files named by the `source` directives.

## Integration points
`sources/linux/drivers/w1/Makefile` consumes `CONFIG_W1` to build the core `wire.o` object. The sourced master Kconfig controls which files from `drivers/w1/masters/Makefile` are built. `W1_CON` corresponds to userspace communication via the connector path described in the help text.

## Risks
Because the master and slave menus are only sourced when `W1` is enabled, any driver selection requires the core subsystem. `W1_CON` defaults on, which can enlarge the enabled feature surface when connector support exists. The help text uses the historic Dallas 1-Wire terminology and assumes users know the bus model.

## Test/build signals
Configuration tests should verify that disabling `W1` hides all nested drivers, enabling it builds the core as built-in or module, and `W1_CON` follows the `CONNECTOR` dependency. Build output should produce the core module name described as `wire` when configured as a module.
