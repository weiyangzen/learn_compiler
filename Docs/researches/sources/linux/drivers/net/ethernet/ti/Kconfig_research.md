# Research: sources/linux/drivers/net/ethernet/ti/Kconfig

## Purpose

This Kconfig file defines the Texas Instruments Ethernet driver menu. It gates TI networking drivers behind architecture, bus, and subsystem dependencies, then exposes options for DaVinci EMAC/MDIO, CPSW variants, K3 AM65 CPSW NUSS and CPTS, QoS offloads, Keystone NETCP, ThunderLAN, and PRU Ethernet drivers.

## Important APIs/Data Structures

- `config NET_VENDOR_TI` is the vendor-level boolean and controls visibility of all TI Ethernet driver prompts.
- `config TI_DAVINCI_EMAC`, `TI_DAVINCI_MDIO`, `TI_CPSW_PHY_SEL`, `TI_CPSW`, `TI_CPSW_SWITCHDEV`, and `TI_CPTS` cover older TI EMAC/CPSW and timestamping support.
- `config TI_K3_AM65_CPSW_NUSS`, `TI_K3_AM65_CPSW_SWITCHDEV`, `TI_K3_AM65_CPTS`, and `TI_AM65_CPSW_QOS` cover K3 AM65/J721E CPSW Ethernet, switchdev, CPTS, and QoS/TAS/IET features.
- `config TI_KEYSTONE_NETCP` and `TI_KEYSTONE_NETCP_ETHSS` cover Keystone NETCP core and Ethernet subsystem support.
- `config TLAN` covers PCI/EISA ThunderLAN devices.
- `config TI_ICSSG_PRUETH`, `TI_ICSSG_PRUETH_SR1`, and `TI_ICSS_IEP` cover PRU Ethernet and industrial Ethernet peripheral support.

## Control Flow

- The top-level vendor symbol is visible only when at least one supported bus or architecture family is present.
- Once `NET_VENDOR_TI` is enabled, each driver option applies its own dependencies and selected support libraries.
- K3 AM65 CPSW NUSS selects the support required by `am65-cpsw-nuss` and `am65-cpsw-ethtool.c`: `NET_DEVLINK`, `TI_DAVINCI_MDIO`, `PHYLINK`, `PAGE_POOL`, and `TI_K3_CPPI_DESC_POOL`.
- QoS support is separately enabled by `TI_AM65_CPSW_QOS` and depends on AM65 CPSW NUSS, TAPRIO, and K3 AM65 CPTS.
- Switchdev and timestamping are split into independent configuration symbols so the build can include or omit those modules.

## Dependencies

- Architecture and platform dependencies include PCI, EISA, ARCH_DAVINCI, ARCH_OMAP2PLUS, ARCH_KEYSTONE, ARCH_K3, OF, PRU remotes, UDMA glue, KEYSTONE DMA/QMSS, COMMON_CLK, and PTP clock support.
- Selected networking infrastructure includes PHYLIB, PHYLINK, PAGE_POOL, NET_DEVLINK, NET_SWITCHDEV, MDIO_BITBANG, REGMAP, MFD_SYSCON, generic allocator, and CPPI descriptor pools.
- The companion `Makefile` consumes these symbols to build the corresponding object files.

## Integration Points

- Integrates TI Ethernet support into the kernel network-driver configuration menu.
- Controls whether `am65-cpsw-ethtool.c` is linked via `CONFIG_TI_K3_AM65_CPSW_NUSS` in the directory Makefile.
- Controls optional code paths in AM65 CPSW ethtool operations through `CONFIG_TI_K3_AM65_CPTS` and `CONFIG_TI_AM65_CPSW_QOS`.
- Provides module naming guidance in help text for several drivers.

## Risks

- Many options have architecture-specific dependencies; enabling `COMPILE_TEST` exists for some drivers but not all K3 paths.
- Optional symbols change runtime feature availability. For example, AM65 timestamp info falls back when CPTS is disabled, and MAC Merge operations return unsupported when QoS is disabled.
- Switchdev, QoS, and CPTS dependencies interact; invalid combinations should be blocked by Kconfig, but feature expectations can still be wrong if users select only the base driver.
- `TI_CPSW_PHY_SEL` is explicitly deprecated in favor of `PHY_TI_GMII_SEL`.

## Test/Build Signals

- Configuration signal: `NET_VENDOR_TI=y` should reveal the TI Ethernet options that match the target architecture.
- Build signal: enabling `CONFIG_TI_K3_AM65_CPSW_NUSS` should build the AM65 CPSW NUSS objects listed in the Makefile, including `am65-cpsw-ethtool.o`.
- Optional-feature signal: enabling `CONFIG_TI_AM65_CPSW_QOS` should make AM65 QoS and MAC Merge ethtool operations available; disabling it should produce `-EOPNOTSUPP` for those callbacks.
- Timestamp signal: enabling `CONFIG_TI_K3_AM65_CPTS` should make AM65 ethtool timestamp info report a PHC index.
