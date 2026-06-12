# Research: sources/linux/drivers/net/phy/qcom/Kconfig

## Purpose
This Kconfig fragment defines the Qualcomm/Atheros PHY driver configuration symbols and their dependency relationships.

## Important APIs/Data Structures
- `QCOM_NET_PHYLIB` is a hidden tristate selected by the concrete Qualcomm PHY drivers to build shared helper code.
- `AT803X_PHY` enables AR8030/AR8031/AR8033/AR8035/IPQ5018 support, selects `QCOM_NET_PHYLIB`, and depends on `REGULATOR`.
- `QCA83XX_PHY` enables QCA833x internal switch PHY support and selects `QCOM_NET_PHYLIB`.
- `QCA808X_PHY` enables QCA808x/QCA8081 support and selects `QCOM_NET_PHYLIB`.
- `QCA807X_PHY` enables QCA8072/QCA8075/PSGMII support, selects `QCOM_NET_PHYLIB` and `PHY_PACKAGE`, and depends on `OF_MDIO`.

## Control Flow
There is no runtime control flow. At configuration time these symbols determine which source files in the qcom PHY directory are compiled and whether the common helper module is included.

## Dependencies
- Depends on generic kernel Kconfig symbols `REGULATOR`, `OF_MDIO`, and `PHY_PACKAGE` where required by the selected driver.
- Coordinates with the qcom `Makefile`, where each symbol maps to one object file.

## Integration Points
- Selected symbols feed the kernel build system and module availability.
- The hidden `QCOM_NET_PHYLIB` symbol ensures drivers using shared functions from `qcom-phy-lib.c` get that object built.

## Risks
- Missing `select QCOM_NET_PHYLIB` would produce unresolved symbols for drivers calling the shared helpers.
- `AT803X_PHY` depends on regulator support because AR8031 registration code exposes PHY regulators.
- `QCA807X_PHY` depends on OF MDIO and package support because the driver reads device-tree package properties and uses PHY package helpers.

## Test/Build Signals
- Build matrix should cover each symbol as built-in and module where practical.
- Important compile combinations include `AT803X_PHY` with `REGULATOR`, `QCA807X_PHY` with `OF_MDIO` and `PHY_PACKAGE`, and all qcom drivers selecting `QCOM_NET_PHYLIB`.
