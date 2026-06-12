# Research: sources/linux/drivers/reset/reset-microchip-sparx5.c

## Purpose
This file implements a one-line switch-core reset controller for Microchip Sparx5 and LAN966x platforms.

## Important APIs/data structures
`struct reset_props` describes protection and reset register offsets and masks. `struct mchp_reset_context` stores CPU and GCB regmaps, reset props, and `reset_controller_dev`. `sparx5_reset_ops` exposes a `.reset` callback.

## Control flow
Probe maps CPU and GCB control regmaps, stores compatible-specific props, registers a one-reset controller, then immediately invokes `sparx5_switch_reset()`. The reset sequence clears protection bits, writes the reset bit, and polls for hardware to clear it.

## Dependencies
The driver depends on OF, platform bus, syscon/regmap, MMIO mapping, polling helpers, and reset-controller APIs.

## Integration points
OF compatibles are `microchip,sparx5-switch-reset` and `microchip,lan966x-switch-reset`. LAN966x can map syscon locally instead of using the global syscon API to support removable PCI usage.

## Risks
This is a global switch reset and the file intentionally registers at `postcore_initcall` so reset occurs before other drivers access the switch core. Regmap mapping differs by platform, so syscon phandles and resources must match the compatible.

## Test/build signals
Built by `CONFIG_RESET_MCHP_SPARX5`. Runtime success requires the initial switch reset and polling completion; failure in probe prevents dependent switch-core users.
