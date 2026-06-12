# Research: sources/linux/drivers/reset/reset-aspeed.c

## Purpose
This file implements an auxiliary-bus reset driver for ASPEED AST2700 reset domains. It controls reset bits in SCU register blocks supplied by a parent auxiliary device.

## Important APIs/data structures
`struct ast2700_reset_signal` maps each reset ID to register offset and bit. `struct aspeed_reset_info` points to a signal table and reset count. `struct aspeed_reset` stores the mapped base, match info, and reset-controller device.

## Control flow
Auxiliary probe receives an MMIO base from platform data, selects signal metadata from the auxiliary ID entry, and registers the reset controller. Assert, deassert, and status read/modify/write the per-ID register and bit.

## Dependencies
The driver depends on `AUXILIARY_BUS`, MMIO accessors, module device-table matching, and the reset-controller framework.

## Integration points
Auxiliary IDs are `sdmc.ast2700-reset0` and `sdmc.ast2700-reset1`. Kconfig `RESET_ASPEED` selects `AUXILIARY_BUS`.

## Risks
All register addressing comes from static AST2700 tables; table mistakes can affect unrelated SCU bits. Parent platform data must be a valid `void __iomem *` base.

## Test/build signals
Built by `CONFIG_RESET_ASPEED`. Runtime signal is successful auxiliary probe and reset-controller registration for both reset domains.
