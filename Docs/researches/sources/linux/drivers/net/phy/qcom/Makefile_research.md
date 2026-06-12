# Research: sources/linux/drivers/net/phy/qcom/Makefile

## Purpose
This Makefile maps Qualcomm/Atheros PHY Kconfig symbols to the object files built by kbuild.

## Important APIs/Data Structures
- `obj-$(CONFIG_QCOM_NET_PHYLIB) += qcom-phy-lib.o` builds the shared helper library.
- `obj-$(CONFIG_AT803X_PHY) += at803x.o` builds AR803x/IPQ5018 support.
- `obj-$(CONFIG_QCA83XX_PHY) += qca83xx.o` builds QCA83xx internal switch PHY support.
- `obj-$(CONFIG_QCA808X_PHY) += qca808x.o` builds QCA808x support.
- `obj-$(CONFIG_QCA807X_PHY) += qca807x.o` builds QCA807x support.

## Control Flow
There is no runtime control flow. kbuild expands each `obj-*` assignment according to the configured Kconfig symbol.

## Dependencies
- Depends on the symbols declared in `sources/linux/drivers/net/phy/qcom/Kconfig`.
- Concrete drivers depend on `qcom-phy-lib.o` through exported helper symbols, so the Kconfig `select` relationships are part of the build contract.

## Integration Points
- Integrates the qcom PHY source directory into the kernel's driver build.
- Allows each PHY family to be compiled independently while sharing `qcom-phy-lib.o`.

## Risks
- Adding a new qcom driver without selecting/building the helper object can lead to unresolved exports.
- Changing object names must be kept in sync with Kconfig symbols and module metadata.

## Test/Build Signals
- Build each qcom PHY symbol individually and in combination to verify object selection.
- Module builds should produce separate driver modules plus the shared helper when selected.
