# Research: sources/linux/drivers/phy/mediatek/phy-mtk-mipi-csi-0-5.c

## Purpose
- Implements the MediaTek MIPI CSI CD-PHY v0.5 receiver PHY driver.
- Supports D-PHY operation on D-PHY or CD-PHY capable hardware, with fixed 4 data plus 1 clock lane mapping.

## Important APIs/Data Structures
- `struct mtk_mipi_cdphy_port` stores device, MMIO base, PHY handle, type, mode, and lane count.
- `enum PHY_TYPE` distinguishes DPHY, CPHY, and CDPHY hardware/mode values.
- `mtk_phy_csi_cdphy_ana_eq_tune()` and `mtk_phy_csi_dphy_ana_eq_tune()` apply analog EQ tuning for both CSIXA and CSIXB banks.
- `mtk_mipi_cdphy_xlate()` validates phandle arguments and selects D-PHY mode.
- `mtk_cdphy_ops` implements `.power_on` and `.power_off`.

## Control Flow
- Probe maps MMIO, reads `num-lanes`, reads optional `phy-type` or defaults to CDPHY, creates one PHY, and registers a custom xlate provider.
- Xlate requires one argument for CD-PHY hardware and no arguments for D-PHY hardware; currently only `PHY_TYPE_DPHY` mode is supported and CD-PHY requires four lanes.
- Power-on forces CD-PHY hardware into D-PHY mode when needed, programs clock-lane mapping across CSIXA/CSIXB, enables byte-clock inversion, runs the correct EQ tuning path, sets reserve/reset-mode fields, and powers on bandgap core and LPF.
- Power-off disables bandgap core and LPF in both banks.

## Dependencies
- Uses generic PHY, OF/device properties, platform MMIO, MediaTek I/O helpers, CSI register definitions, and MIPI PHY DT binding constants.

## Integration Points
- Camera/CSI receiver consumers acquire this PHY through the custom xlate function.
- The hardware-specific compatible is `mediatek,mt8365-csi-rx`.

## Risks
- Only D-PHY mode and a single 4D1C lane mapping are supported.
- Invalid lane count or phandle argument shape fails xlate.
- EQ tuning values are fixed and may need extension for additional SoCs or lane modes.

## Test/Build Signals
- `CONFIG_PHY_MTK_MIPI_CSI_0_5` builds this module as `phy-mtk-mipi-csi-0-5`.
- Runtime validation is successful PHY xlate and camera link operation without unsupported-type errors.
