# Research: sources/linux/drivers/reset/reset-eic7700.c

## Purpose
This file implements reset control for ESWIN EIC7700 SoCs. It maps a large table of reset IDs to register offsets and bits under the SYSCRG reset block.

## Important APIs/data structures
`struct eic7700_reset_data` stores a regmap and reset-controller device. `struct eic7700_reg` maps each reset ID to a register and bit. The `EIC7700_RESET()` macro populates `eic7700_reset[]`. Ops implement assert, deassert, and reset.

## Control flow
Probe maps the MMIO resource, creates a regmap, initializes the reset controller with `ARRAY_SIZE(eic7700_reset)` IDs, clears boot information via `SYSCRG_CLEAR_BOOT_INFO_OFFSET`, and registers the provider. Assert clears a bit, deassert sets it, and reset performs assert then deassert.

## Dependencies
The driver depends on platform bus, OF matching, regmap MMIO, bit operations, and reset-controller APIs.

## Integration points
The OF compatible is `eswin,eic7700-reset`. Kconfig `RESET_EIC7700` defaults to `ARCH_ESWIN`.

## Risks
The reset table is the core hardware contract; incorrect table entries affect unrelated reset lines. The assert/deassert polarity is active-low at the register bit level and must match hardware.

## Test/build signals
Built by `CONFIG_RESET_EIC7700`. Probe success requires MMIO mapping, regmap initialization, and reset-controller registration.
