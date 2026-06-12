# Research: sources/linux/drivers/power/reset/axxia-reset.c

## Purpose
Implements restart handling for LSI Axxia systems using a syscon/regmap reset control register.

## Important APIs/Data Structures
Important functions are `axxia_restart_handler`, `axxia_reset_probe`, the OF match table `of_axxia_reset_match`, and the built-in `axxia_reset_driver`.

## Control Flow
Probe obtains the syscon regmap and reset offset/value data from device-tree resources, then registers a managed `SYS_OFF_MODE_RESTART` handler. On restart, the handler writes the reset command through regmap and waits for hardware reset to occur.

## Dependencies
Depends on Axxia architecture selection, OF platform probing, syscon/regmap, and the sys-off restart API.

## Integration Points
Built by `POWER_RESET_AXXIA` and registered as a built-in platform driver. It feeds the generic restart path for Axxia boards.

## Risks
If the syscon phandle or offset is wrong, restart silently fails after the write. Because reset should not return, error handling is limited. Built-in registration assumes the syscon provider is available when probed.

## Test/Build Signals
Build under `ARCH_AXXIA`. Runtime tests should verify probe against the expected compatible, successful sys-off registration, and a reboot that writes the configured syscon reset register.
