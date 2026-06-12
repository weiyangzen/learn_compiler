# Research: sources/linux/drivers/reset/reset-ma35d1.c

## Purpose
This file implements the Nuvoton MA35D1 reset controller and restart handler.

## Important APIs/data structures
`struct ma35d1_reset_data` stores MMIO base and reset-controller device. A static table maps reset IDs to register offsets and bit positions. `ma35d1_reset_ops` supports assert, deassert, and status.

## Control flow
Probe maps the reset register block, initializes the reset controller with `MA35D1_RESET_COUNT`, registers a restart handler, and registers the provider. Reset update routines set or clear table-defined bits; status reads the mapped register bit.

## Dependencies
The driver depends on platform bus, OF matching, MMIO, sys-off restart APIs, and reset-controller APIs.

## Integration points
The OF compatible is `nuvoton,ma35d1-reset`. Kconfig `RESET_NUVOTON_MA35D1` defaults to `ARCH_MA35`.

## Risks
Correctness depends on the reset table matching binding IDs. Restart handling writes SoC reset controls and failure to register it is only warned.

## Test/build signals
Built by `CONFIG_RESET_NUVOTON_MA35D1`. Probe requires one MMIO resource and a compatible node.
