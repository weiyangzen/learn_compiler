# Research: sources/linux/drivers/pinctrl/berlin/berlin-bg4ct.c

## Purpose
This file provides Berlin BG4CT pinmux descriptors and platform-driver registration. Unlike older Berlin files that use a parent syscon regmap, BG4CT maps its own MMIO resource and creates a regmap directly for SoC, AVIO, and system-manager pinctrl banks.

## Important APIs/Data Structures
The descriptor arrays are `berlin4ct_soc_pinctrl_groups[]`, `berlin4ct_avio_pinctrl_groups[]`, and `berlin4ct_sysmgr_pinctrl_groups[]`. They are wrapped by three `struct berlin_pinctrl_desc` instances and selected by `berlin4ct_pinctrl_match[]` compatible entries: `marvell,berlin4ct-soc-pinctrl`, `marvell,berlin4ct-avio-pinctrl`, and `marvell,berlin4ct-system-pinctrl`.

## Control Flow
Probe obtains match data, allocates a `regmap_config`, maps the first MMIO resource, initializes an MMIO regmap with 32-bit registers and stride 4, then calls `berlin_pinctrl_probe_regmap()` with the selected descriptor. The platform driver is registered built-in.

## Dependencies
The file depends on `berlin.c` for common state building and mux programming, `devm_platform_get_and_ioremap_resource()`, `devm_regmap_init_mmio()`, and OF platform matching. It also depends on `REGMAP_MMIO` selected by the Berlin Kconfig core.

## Integration Points
Device-tree nodes choose the relevant BG4CT register bank by compatible string. Pinctrl states consume the descriptor-provided function and group names. The direct regmap path integrates with the same common Berlin core used by the older descriptor files.

## Risks
The direct `max_register = resource_size(res)` configuration must match the mapped register range. A compatible string mapped to the wrong descriptor would program unrelated registers. The tables include many storage, transport-stream, smart-card, SPI, USB, I2C, audio, and system-manager functions, so descriptor drift is the main behavioral risk.

## Test/Build Signals
Build with `CONFIG_PINCTRL_BERLIN_BG4CT` should compile this object and the common core. Runtime validation includes successful probing of all three BG4CT compatible variants, regmap initialization without resource errors, and pinctrl state tests for one group in each bank.
