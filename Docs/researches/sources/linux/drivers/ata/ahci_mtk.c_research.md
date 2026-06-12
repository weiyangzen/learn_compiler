# Research: sources/linux/drivers/ata/ahci_mtk.c

## Purpose
`ahci_mtk.c` is a small MediaTek AHCI platform wrapper. It enables the SATA mode bit in a syscon when requested by DT, sequences three reset lines around the PHY and AXI path, and then delegates normal AHCI behavior to the generic platform driver.

## Important APIs/Data Structures
- `struct mtk_ahci_plat`: stores the optional syscon regmap and three reset controls (`axi`, `sw`, `reg`).
- `mtk_ahci_parse_property()`: looks for `mediatek,phy-mode` and sets the `SYS_CFG_SATA_EN` bit in the referenced syscon.
- `mtk_ahci_platform_resets()`: acquires optional exclusive reset controls and performs assert/deassert sequencing for AXI, PHY digital, and PHY register reset domains.
- `mtk_ahci_probe()`: main bring-up path.

## Control Flow
Probe allocates `mtk_ahci_plat`, gets generic AHCI resources, attaches the private structure to `hpriv->plat_data`, optionally enables SATA mode through a syscon phandle, performs the reset sequence, enables generic resources, and activates the host through `ahci_platform_init_host()`. There is no custom runtime data path or reset handling after probe; PM reuses the generic platform suspend/resume callbacks unchanged.

## Dependencies
- Generic AHCI platform framework and `ahci_platform_ops`.
- Linux reset-controller API.
- Linux regmap/syscon and device-tree property helpers.

## Integration Points
- The driver’s only SoC contract is its DT integration: an optional `mediatek,phy-mode` syscon phandle plus optional named resets.
- It uses `hpriv->plat_data` only as scratch storage for reset and regmap handles; generic AHCI logic remains unchanged.

## Risks
- Reset ordering is the main hardware-specific behavior; changing the assert/deassert order could leave the PHY or AXI fabric in a bad state.
- The optional syscon write happens without read-back validation; an incorrect phandle would only fail at lookup time.
- Because the rest of the behavior is generic, failures tend to cluster in reset and DT wiring rather than in the data path.

## Test/Build Signals
- Registration signals are `module_platform_driver(mtk_ahci_driver)` and the `mediatek,mtk-ahci` OF match.
- PM uses stock `ahci_platform_suspend`/`ahci_platform_resume`.
- Runtime success signals are clean reset acquisition, successful SATA mode enable when requested, and normal host activation through the generic AHCI platform layer.
