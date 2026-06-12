# Research: sources/linux/drivers/net/phy/mscc/mscc_serdes.h

## Purpose

This header exposes the minimal register constants and public prototype needed for the VSC85xx 6G SerDes configuration helper. It is included by both the SerDes implementation and the main MSCC driver.

## Important APIs and Data Structures

- `vsc85xx_sd6g_config_v2(struct phy_device *phydev)` is the only declared function and is the entry point for the SerDes configuration sequence.
- `PHY_S6G_PLL5G_CFG2_GAIN_MASK` and `PHY_S6G_PLL5G_CFG2_ENA_GAIN` define LCPLL gain manipulation used for detune/tune.
- Position macros for DES configuration fields and register offset macros for DES, input-buffer, GP, and DFT configuration are consumed by `mscc_serdes.c`.

## Control Flow

The header has no executable control flow. It supports the control flow in `mscc_main.c` and `mscc_serdes.c`: the main driver selects host SerDes mode and calls `vsc85xx_sd6g_config_v2()`, while the implementation uses these register offsets and positions to program calibration and final operating-mode values.

## Dependencies

The header assumes `struct phy_device`, `BIT()`, and `GENMASK()` are defined by the including C files. It has no direct includes of its own. Its constants complement the larger MSCC register map in `mscc.h`.

## Integration Points

- `mscc_main.c` includes this header to call `vsc85xx_sd6g_config_v2()`.
- `mscc_serdes.c` includes this header to use the local S6G register offsets and field positions.
- The header forms the narrow public boundary between package-level PHY initialization and detailed SerDes calibration.

## Risks

- The include guard closing comment names `_MSCC_PHY_SERDES_H_` while the actual guard is `_MSCC_SERDES_PHY_H_`; this is cosmetic but can confuse maintenance.
- Because the header does not include the types or bit helpers it uses, include order must continue to provide them.
- Only a subset of S6G register definitions lives here; nearby values in `mscc.h` must remain consistent with these offsets.

## Test and Build Signals

Compile validation should catch missing `struct phy_device` or bit-helper context in any new include site. Runtime coverage comes indirectly through `vsc85xx_sd6g_config_v2()` being called for package PHYs in SGMII and QSGMII modes and completing calibration without timeout.
