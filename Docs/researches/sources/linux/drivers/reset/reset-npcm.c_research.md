# Research: sources/linux/drivers/reset/reset-npcm.c

## Purpose
This file implements the Nuvoton NPCM BMC reset controller. It also performs SoC-specific USB reset setup, registers a restart handler, and for NPCM8xx creates an auxiliary clock-controller device.

## Important APIs/data structures
`struct npcm_reset_info` describes per-SoC IPSRST register arrays and module-reset metadata. `struct npcm_rc_data` stores MMIO base, GCR regmap, reset-controller device, and info pointer. `npcm_rc_ops` supports assert, deassert, status, and custom xlate.

## Control flow
Probe maps reset-controller MMIO, selects match data, configures two-cell translation, registers the reset provider, optionally registers restart handling, runs USB reset setup, and may register an NPCM8xx clock auxiliary device. Reset xlate maps bank/bit style specifiers to packed IDs. Assert/deassert set or clear bits in indexed IPSRST registers; status reads them.

## Dependencies
The driver depends on OF, platform bus, syscon/regmap, auxiliary bus, MMIO, sys-off restart APIs, and reset-controller APIs.

## Integration points
OF compatibles are `nuvoton,npcm750-reset` and `nuvoton,npcm845-reset`. USB reset setup reads the GCR module-disable register and toggles USB PHY controls. NPCM8xx clock integration uses an auxiliary device named from reset-controller state.

## Risks
The USB setup path has many SoC-specific bit decisions based on module-disable state. The reset xlate must validate register bank and bit. Restart is tied to the reset controller's software-reset register.

## Test/build signals
Built by `CONFIG_RESET_NPCM`, which selects `AUXILIARY_BUS`. Runtime success requires reset MMIO, match data, and usually a valid `nuvoton,sysgcr` phandle or compatible fallback.
