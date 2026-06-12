# Research: sources/linux/drivers/power/reset/ocelot-reset.c

## Purpose
Implements Microsemi Ocelot/Sparx reset handling through syscon/regmap-controlled reset registers.

## Important APIs/Data Structures
Important data includes the private reset context, OF match table, restart handler, and platform probe function for `ocelot-reset`.

## Control Flow
Probe obtains a syscon regmap and reset control offsets from device-tree, then registers a restart handler. On restart, it writes the reset bit pattern and waits for hardware reset.

## Dependencies
Depends on Ocelot/Sparx platform symbols or compile-test, `MFD_SYSCON`, regmap, OF, and restart/sys-off infrastructure.

## Integration Points
Selected by `POWER_RESET_OCELOT_RESET`; it provides SoC-level reboot integration for Microsemi switch/SoC platforms.

## Risks
Incorrect syscon offsets or missing regmap providers prevent reset. Reset values are hardware-specific and may need to preserve unrelated bits.

## Test/Build Signals
Build with `MSCC_OCELOT`, `ARCH_SPARX5`, or compile-test. Runtime tests should verify DT binding, regmap writes, and actual reboot.
