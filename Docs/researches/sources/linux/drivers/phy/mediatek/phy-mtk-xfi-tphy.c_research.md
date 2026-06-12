# Research: sources/linux/drivers/phy/mediatek/phy-mtk-xfi-tphy.c

## Purpose
`phy-mtk-xfi-tphy.c` implements the MediaTek XFI T-PHY provider for 1G, 2.5G, 5G, and 10G Ethernet SerDes modes. It programs a single PHY instance for SGMII, 1000BASE-X, 2500BASE-X, 5GBASE-R, 10GBASE-R, and USXGMII, including PCS selection, PLL/CDR/RXFE/TX tuning, reset, and clock control.

## Important APIs and Data Structures
- `struct mtk_xfi_tphy` stores the register base, device pointer, exclusive reset control, two clocks, and the `da_war` flag for a 10GBASE-R erratum workaround.
- `mtk_xfi_tphy_setup()` is the central mode-programming routine. It classifies the Ethernet interface speed, selects LynxI PCS or USXGMII PCS, applies many bitfield updates and literal register presets, releases PCS reset, switches PCS generation, and enables MAC/TX data.
- Generic PHY operations are `mtk_xfi_tphy_power_on()`, `mtk_xfi_tphy_power_off()`, `mtk_xfi_tphy_set_mode()`, and `mtk_xfi_tphy_reset()`.
- Probe acquires `topxtal` and `xfipll` clocks, an exclusive reset control, the MMIO resource, optional `mediatek,usxgmii-performance-errata`, and registers a single simple OF PHY.

## Control Flow
- Probe validates the OF node, allocates state, maps registers, gets clocks and reset, records the errata flag, creates the PHY, stores driver data, and registers `of_phy_simple_xlate`.
- Power-on only enables clocks. Power-off disables them.
- Reset asserts the reset controller, waits, deasserts it, and waits again.
- `set_mode()` accepts only `PHY_MODE_ETHERNET` and a supported Ethernet interface submode. It rejects all other modes with `-EINVAL`.
- `mtk_xfi_tphy_setup()` configures hardware based on speed class: 1G/2.5G use LynxI PCS and Gen2 PCS mode, while 5G/10G/USXGMII use USXGMII PCS and Gen3 PCS mode. It also applies different RX/TX analog presets, updates PHYA speed selection, releases PCS reset, enters P0, clears update strobes, enables MAC clock, and finally enables TX data.

## Dependencies
- Kernel frameworks visible from includes: generic PHY, Ethernet PHY interface definitions, platform driver, OF, clocks, reset controller, MMIO, and module support.
- Register access helpers come from `phy-mtk-io.h`.
- Supported mode values come from the kernel `phy_interface_t` namespace used in the file.

## Integration Points
- Ethernet MAC or PCS drivers call generic PHY `.set_mode` with `PHY_MODE_ETHERNET` and an Ethernet interface submode.
- Device tree must provide the MMIO resource, `topxtal` and `xfipll` clocks, reset controller, and optional `mediatek,usxgmii-performance-errata`.
- The driver exposes one PHY via `of_phy_simple_xlate` for compatible `mediatek,mt7988-xfi-tphy`.

## Risks
- `mtk_xfi_tphy_setup()` contains many literal register offsets and magic values. Small mistakes can break link training or only affect specific speeds.
- Power-on does not automatically reset or configure a mode; clients must call operations in a sensible order.
- The 10GBASE-R DA workaround is conditional on both DT flag and 10GBASE-R mode. Misstating the property can regress performance or apply an unnecessary analog override.
- The setup function uses fixed sleeps after PCS/reset state changes; insufficient settling on new silicon revisions would cause intermittent link failures.
- Unsupported submodes return `-EINVAL`, so MAC-side mode negotiation must not pass unlisted interface values.

## Test and Build Signals
- Build coverage needs generic PHY, platform device, OF, reset controller, clock, and Ethernet PHY interface definitions.
- Probe validation should exercise missing clock/reset/resource failure paths and successful provider registration.
- Runtime validation should test each accepted submode: SGMII, 1000BASE-X, 2500BASE-X, 5GBASE-R, 10GBASE-R, and USXGMII.
- Link tests should verify PCS selection, MAC clock enable, TX data enable, reset sequencing, and the optional 10GBASE-R errata path.
