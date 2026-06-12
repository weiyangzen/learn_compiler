# Research: sources/linux/drivers/staging/octeon/Kconfig

## Purpose
Defines the build option for the Cavium Octeon on-board Ethernet driver.

## Important APIs/Data Structures
`config OCTEON_ETHERNET` is a tristate option depending on `CAVIUM_OCTEON_SOC || COMPILE_TEST` and `NETDEVICES`. It selects `PHYLIB` and `MDIO_OCTEON`.

## Control Flow
When enabled, Kbuild includes the Octeon Ethernet module or built-in object. The help text scopes support to CN3XXX and CN5XXX Octeon processors.

## Dependencies
Requires network device support and either native Octeon SoC support or compile-test stubs. PHYLIB and Octeon MDIO are selected automatically.

## Integration Points
Feeds the Octeon staging Makefile, producing `octeon-ethernet`.

## Risks
Compile-test uses local stubs and cannot validate actual hardware behavior. Selecting MDIO support does not guarantee a usable device-tree PHY description at runtime.

## Test/Build Signals
`CONFIG_OCTEON_ETHERNET=m` should build `octeon-ethernet.ko`; native Octeon boots should bind to compatible PIP nodes.
