# Research: sources/linux/drivers/net/ethernet/qualcomm/emac/Makefile

## Purpose
This Makefile defines the Qualcomm EMAC Gigabit Ethernet kbuild target. It builds the `qcom-emac` composite object when `CONFIG_QCOM_EMAC` is enabled.

## Important APIs and Data Structures
- `obj-$(CONFIG_QCOM_EMAC) += qcom-emac.o` gates the driver on the EMAC Kconfig symbol.
- `qcom-emac-objs` combines `emac.o`, `emac-mac.o`, `emac-phy.o`, `emac-sgmii.o`, `emac-ethtool.o`, and SGMII platform variants for `fsm9900`, `qdf2432`, and `qdf2400`.

## Control Flow
When `CONFIG_QCOM_EMAC` is `y` or `m`, kbuild compiles the listed implementation objects and links them into `qcom-emac.o` or a module. When the symbol is disabled, no EMAC object is produced even though the parent Qualcomm Makefile still enters the directory.

## Dependencies
The file depends on the EMAC source files listed in `qcom-emac-objs` and on the `CONFIG_QCOM_EMAC` symbol declared in the Qualcomm Kconfig file.

## Integration Points
This Makefile is reached through `sources/linux/drivers/net/ethernet/qualcomm/Makefile`. It integrates MAC, PHY, SGMII, platform-specific SGMII, ethtool, and main driver code into one driver unit.

## Risks
The composite object list must remain complete: omitting `emac-phy.o` would remove MDIO/PHY setup, omitting `emac-ethtool.o` would leave `emac_set_ethtool_ops()` unresolved if called, and omitting SGMII variants could break platform matching.

## Test and Build Signals
The build signal is successful creation of `qcom-emac.o` for built-in or module configurations. Link errors are likely to expose missing object entries because the EMAC files provide cross-file functions such as MAC bring-up, PHY configuration, SGMII operations, and ethtool setup.
