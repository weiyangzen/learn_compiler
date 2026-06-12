# Research: sources/linux/drivers/net/ethernet/qualcomm/Kconfig

## Purpose
This Kconfig file defines the Qualcomm Ethernet vendor menu and the selectable drivers under it. It gates all Qualcomm Ethernet options behind `NET_VENDOR_QUALCOMM`, declares QCA7000 transport variants, Qualcomm EMAC Gigabit Ethernet, Qualcomm PPE Ethernet, and includes the RMNET Kconfig subtree.

## Important APIs and Data Structures
- `config NET_VENDOR_QUALCOMM` is the vendor-level boolean that controls whether Qualcomm Ethernet driver questions are shown.
- `config QCA7000` is a hidden tristate selected by SPI and UART transport drivers.
- `config QCA7000_SPI` selects QCA7000 and depends on `SPI_MASTER && OF`; it builds the `qcaspi` module.
- `config QCA7000_UART` selects QCA7000 and depends on `SERIAL_DEV_BUS && OF`; it builds the `qcauart` module.
- `config QCOM_EMAC` is the EMAC Gigabit Ethernet driver option and depends on DMA and MMIO support while selecting `CRC32` and `PHYLIB`.
- `config QCOM_PPE` is the packet process engine driver option, depending on common clock, MMIO, OF, and either Qualcomm architecture or compile testing.
- `source "drivers/net/ethernet/qualcomm/rmnet/Kconfig"` integrates the RMNET options.

## Control Flow
Kconfig evaluation first presents `NET_VENDOR_QUALCOMM`; when disabled, all nested driver prompts are skipped. When enabled, transport-specific QCA7000 prompts can select the hidden common option, EMAC and PPE can be enabled independently if dependencies are met, and RMNET contributes additional nested configuration.

## Dependencies
Dependencies are expressed entirely as Kconfig constraints and selects: SPI, serial device bus, Open Firmware, DMA, MMIO, CRC32, PHYLIB, COMMON_CLK, REGMAP_MMIO, ARCH_QCOM, and COMPILE_TEST.

## Integration Points
The symbols declared here are consumed by `sources/linux/drivers/net/ethernet/qualcomm/Makefile` and `sources/linux/drivers/net/ethernet/qualcomm/emac/Makefile` to decide which objects and subdirectories enter the build.

## Risks
Dependency mismatches can hide drivers unexpectedly or allow compile configurations without required subsystem APIs. `QCA7000` has no prompt and relies on transport drivers selecting it, so direct user selection is not intended. The EMAC prompt describes features such as WOL, RSS, and PTP, but actual built functionality also depends on the corresponding driver source files.

## Test and Build Signals
Useful build signals are `allyesconfig` or targeted configs that enable `QCA7000_SPI`, `QCA7000_UART`, `QCOM_EMAC`, `QCOM_PPE`, and RMNET under `NET_VENDOR_QUALCOMM`. Expected module names from help text are `qcaspi`, `qcauart`, and `qcom-ppe`, while EMAC is built from the EMAC Makefile under `CONFIG_QCOM_EMAC`.
