# Research: sources/linux/drivers/phy/marvell/phy-mmp3-hsic.c

## Purpose
- Implements a compact Marvell MMP3 HSIC PHY provider.
- Enables HSIC mode and PLL bypass during generic PHY initialization.

## Important APIs/Data Structures
- `struct mmp3_hsic_data` stores the mapped HSIC register base.
- `mmp3_hsic_phy_init()` updates `HSIC_CTRL`, setting `HSIC_ENABLE` and `PLL_BYPASS`.
- `mmp3_hsic_phy_ops` exposes only `.init`.

## Control Flow
- Probe allocates private data, maps the first resource with `devm_platform_get_and_ioremap_resource()`, creates one PHY, stores private data with `phy_set_drvdata()`, and registers an `of_phy_simple_xlate` provider.
- Init reads `HSIC_CTRL`, sets the enable and bypass bits, writes the value back, and returns success.

## Dependencies
- Uses generic PHY, platform device resources, OF match tables, module infrastructure, and relaxed MMIO access.
- The supported compatible is `marvell,mmp3-hsic-phy`.

## Integration Points
- HSIC consumers call `phy_init()` through the generic PHY framework.
- The provider is simple, with no custom xlate arguments or lane selection.

## Risks
- No status polling exists, so register writes are assumed to take effect.
- No exit or power-off callback clears `HSIC_ENABLE`.
- PLL bypass is unconditional and must match the board/SoC integration.

## Test/Build Signals
- `MODULE_DEVICE_TABLE(of, ...)` and `module_platform_driver()` provide module autoloading.
- Runtime validation is the HSIC controller reaching a usable link after `phy_init()`.
