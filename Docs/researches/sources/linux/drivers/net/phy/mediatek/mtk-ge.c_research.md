# Research: sources/linux/drivers/net/phy/mediatek/mtk-ge.c

## Purpose

`mtk-ge.c` is the MediaTek gigabit Ethernet PHY driver for the integrated PHYs in MT7530 and MT7531 switch devices. It registers two `struct phy_driver` entries keyed by exact PHY IDs and supplies the model-specific `config_init` routines needed to apply analog, DSP, low-power, and delay tuning before normal phylib operation.

## Important APIs/Data Structures

- `mtk_gephy_config_init()` is the shared initialization routine for both supported PHYs. It enables hardware auto-downshift, adjusts token-ring DSP ready timing, updates LPI MSE thresholds in `MDIO_MMD_VEND1`, and sets the near-echo noise threshold.
- `mt7530_phy_config_init()` extends the shared setup with an extended-page write to `MTK_PHY_RG_LPI_PCS_DSP_CTRL_REG11`.
- `mt7531_phy_config_init()` extends the shared setup with link-down power saving, RX ADC low-power bias, and TX pair delay selections for GBE and test modes.
- `mtk_gephy_driver[]` binds the two PHY IDs to phylib callbacks. Both entries use generic suspend/resume, no-ack interrupt handling, and MediaTek page access callbacks from `mtk.h`.
- Register constants are local where specific to these switch PHYs, while page and token-ring helper declarations come from `mtk.h`.

## Control Flow

During module registration, `module_phy_driver(mtk_gephy_driver)` exposes the two PHY definitions to the MDIO/PHY core. When phylib matches an MT7530 or MT7531 PHY ID, it calls the respective `.config_init` callback. Both callbacks first run `mtk_gephy_config_init()` and then write their model-specific tuning registers. Interrupt callbacks intentionally avoid PHY-local interrupt programming because the containing switch handles interrupt delivery.

## Dependencies

This file depends on Linux phylib APIs such as `phy_modify_paged()`, `phy_write_paged()`, `phy_modify_mmd()`, `phy_set_bits()`, `genphy_suspend()`, and `genphy_resume()`. It depends on `linux/bitfield.h` for `GENMASK()` and `FIELD_PREP()`. It also depends on the local MediaTek helper contract in `mtk.h`, especially `MTK_PHY_PAGE_EXTENDED_1`, `MTK_PHY_AUX_CTRL_AND_STATUS`, `MTK_PHY_ENABLE_DOWNSHIFT`, `mtk_tr_modify()`, `mtk_phy_read_page()`, and `mtk_phy_write_page()`.

## Integration Points

The driver integrates with the MDIO device table through exact matches for `MTK_GPHY_ID_MT7530` and `MTK_GPHY_ID_MT7531`. It integrates with the common MediaTek PHY library through the token-ring and page callbacks, and with phylib through the `struct phy_driver` callback table. Since these PHYs live behind switch hardware, interrupt integration is delegated to switch-level handling rather than using PHY interrupt acknowledge paths.

## Risks

The register writes are mostly board-independent tuning values; incorrect masks or field values can change analog behavior, EEE/LPI stability, downshift behavior, or pair timing across every matched PHY. `mtk_tr_modify()` performs page switching internally, so callers must not assume the selected page is preserved. Interrupt callbacks deliberately use no-ack generic handlers; changing this without coordinating switch interrupt behavior could lose or duplicate link events.

## Test/Build Signals

Build coverage comes from compiling the MediaTek PHY driver with the kernel PHY subsystem enabled. Runtime signals include successful MDIO matching of MT7530/MT7531 IDs, absence of MDIO write errors during `config_init`, stable link-up/down transitions through the switch interrupt path, and expected downshift/LPI behavior under marginal cable and low-power tests. There are no local self-tests in this file.
