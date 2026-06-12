# Research: sources/linux/drivers/reset/reset-axs10x.c

## Purpose
This file implements a Synopsys AXS10x reset driver that provides pulse-style resets for up to 32 reset lines.

## Important APIs/data structures
`struct axs10x_rst` stores the reset MMIO base and `reset_controller_dev`. `AXS10X_MAX_RESETS` defines 32 reset lines. `axs10x_reset_ops` only implements `.reset`.

## Control flow
Probe maps the reset register resource, initializes a reset controller with 32 lines and one-cell default translation, and registers it. A reset operation writes `BIT(id)` to the reset register.

## Dependencies
The driver depends on platform bus, OF matching, MMIO resource mapping, and reset-controller APIs.

## Integration points
The OF compatible is `snps,axs10x-reset`. Kconfig defaults to `ARC_PLAT_AXS10X`.

## Risks
The provider cannot guarantee persistent assert/deassert states because only pulse reset is implemented. Consumers that require explicit assert/deassert will receive unsupported-operation behavior through the framework.

## Test/build signals
Built by `CONFIG_RESET_AXS10X`. Probe requires one MMIO resource and matching device-tree node.
