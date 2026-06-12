# Research: sources/linux/drivers/power/reset/ep93xx-restart.c

## Purpose
Implements Cirrus EP93XX restart support as an auxiliary-bus driver backed by syscon/regmap access.

## Important APIs/Data Structures
Key structures and functions are `struct ep93xx_restart`, `ep93xx_restart_handle`, `ep93xx_reboot_probe`, and the auxiliary device ID table `ep93xx_reboot_ids`.

## Control Flow
The auxiliary probe allocates private state, obtains the EP93XX syscon/regmap context, sets up a restart notifier, and registers it. The handler writes the required reset bits and delays/spins for hardware reset.

## Dependencies
Depends on `AUXILIARY_BUS`, EP93XX SoC helper headers, syscon/regmap, delays, and restart notifier APIs.

## Integration Points
Selected by `POWER_RESET_EP93XX`; it is instantiated by the EP93XX MFD/syscon auxiliary infrastructure and participates in the generic restart notifier chain.

## Risks
Auxiliary device binding must match the provider name exactly. Register writes are SoC-specific and restart should not return. Notifier cleanup depends on auxiliary driver remove behavior outside this source summary.

## Test/Build Signals
Build with `POWER_RESET_EP93XX` and auxiliary-bus support. Runtime tests should bind the auxiliary device, register the notifier, and perform restart on EP93XX hardware or a regmap-instrumented test.
