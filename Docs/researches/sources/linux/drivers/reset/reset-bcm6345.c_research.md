# Research: sources/linux/drivers/reset/reset-bcm6345.c

## Purpose
This file implements reset control for Broadcom BCM6345-style reset blocks and EPHY control compatibles.

## Important APIs/data structures
`struct bcm6345_reset` stores MMIO base and `reset_controller_dev`. Constants define 32 reset lines and sleep bounds used for pulse reset. `bcm6345_reset_ops` supports assert, deassert, reset, and status.

## Control flow
Probe maps a single MMIO resource, exposes 32 reset IDs, and registers the controller. Assert/deassert update one bit. Reset asserts, sleeps for 10-20 ms, then deasserts. Status reads the bit.

## Dependencies
The driver depends on platform bus, OF matching, MMIO, sleep helpers, and reset-controller APIs.

## Integration points
OF compatibles are `brcm,bcm6345-reset` and `brcm,bcm63xx-ephy-ctrl`. Kconfig defaults to `BMIPS_GENERIC`.

## Risks
The reset pulse sleep duration is fixed for all lines. If a consumer expects a different minimum pulse width, behavior must be handled outside this driver.

## Test/build signals
Built by `CONFIG_RESET_BCM6345`. Runtime probe requires one MMIO resource and a compatible node.
