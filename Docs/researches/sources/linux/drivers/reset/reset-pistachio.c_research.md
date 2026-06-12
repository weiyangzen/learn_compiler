# Research: sources/linux/drivers/reset/reset-pistachio.c

## Purpose
This file implements reset control for Imagination Technologies Pistachio SoCs.

## Important APIs/data structures
`struct pistachio_reset_data` stores a peripheral syscon regmap and `reset_controller_dev`. `pistachio_reset_shift()` maps reset IDs to bit positions in the soft reset register. `pistachio_reset_ops` supports assert and deassert.

## Control flow
Probe obtains the parent syscon regmap, exposes reset IDs up to `PISTACHIO_RESET_MAX`, and registers the provider. Assert/deassert update the soft reset register bit corresponding to the ID.

## Dependencies
The driver depends on OF, platform bus, `MFD_SYSCON`, regmap, and reset-controller APIs plus Pistachio reset binding IDs.

## Integration points
The OF compatible is `img,pistachio-reset`. Consumers use binding IDs from the Pistachio reset header.

## Risks
The provider relies on parent-node syscon layout. No status or pulse reset operation is implemented, so consumers needing those semantics are unsupported.

## Test/build signals
Built by `CONFIG_RESET_PISTACHIO`. Probe success requires a valid parent syscon regmap.
