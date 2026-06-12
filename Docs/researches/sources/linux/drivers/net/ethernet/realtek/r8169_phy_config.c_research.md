# Research: sources/linux/drivers/net/ethernet/realtek/r8169_phy_config.c

## Purpose

`r8169_phy_config.c` contains Realtek PHY initialization sequences for the r8169 driver family. It maps `enum mac_version` values to chip-specific PHY programming functions, applies firmware when required, tunes EEE/ALDPS/10M behavior, writes PHY pages and vendor MMD/OCP-like parameter registers, and exports the single entry point used by the main driver to configure PHY hardware after `phy_init_hw()`.

## Important APIs/Data Structures

- `typedef void (*rtl_phy_cfg_fct)(struct rtl8169_private *tp, struct phy_device *phydev)` defines the signature for per-chip PHY configuration routines.
- `struct phy_reg { u16 reg; u16 val; }` represents simple register/value write batches for legacy page-based PHY programming.
- `__rtl_writephy_batch()` and `rtl_writephy_batch()` serialize bulk PHY writes under the MDIO bus lock.
- Helper functions encode recurring vendor access patterns: `r8168d_modify_extpage()`, `r8168d_phy_param()`, `r8168g_phy_param()`, and `rtl8125_phy_param()`.
- EEE helper functions include `rtl8168f_config_eee_phy()`, `rtl8168g_config_eee_phy()`, `rtl8168h_config_eee_phy()`, `rtl8125_common_config_eee_phy()`, and `rtl8125_config_eee_phy()`.
- Power/link helper functions include `rtl8168g_disable_aldps()`, `rtl8168g_enable_gphy_10m()`, `rtl8168g_phy_adjust_10m_aldps()`, and `rtl8125_legacy_force_mode()`.
- `r8169_hw_phy_config()` is the exported dispatch API. It owns a `mac_version` indexed function pointer table and invokes the matching per-chip routine when one exists.

## Control Flow

The main driver calls `r8169_hw_phy_config(tp, phydev, tp->mac_version)` from PHY startup. This function indexes the static `phy_configs[]` table by `enum mac_version`; a `NULL` entry means no special PHY sequence is required, otherwise the selected routine runs against the already attached `phy_device`.

Most older RTL8169/RTL8168C/D/E/F routines write fixed page/register batches, then apply targeted tweaks with `phy_set_bits()`, `phy_clear_bits()`, `phy_modify()`, or `phy_modify_paged()`. Some D/E/F/G-family paths call `r8169_apply_firmware(tp)` before or during tuning. The RTL8168D paths also inspect efuse data via `rtl8168d_efuse_read()` and conditionally verify that the chipset is ready before firmware application.

RTL8168G/H/EP/8117-era routines shift to page and parameter helpers that tune channel estimation, ALDPS, 10M GPHY behavior, switching regulator behavior, ADC bias, R-tune/PGA-retune, and EEE. Shared helpers keep repeated ALDPS and EEE setup consistent while still allowing revision-specific register sequences.

RTL8125/8126/8127 routines use newer vendor parameter access, MMD/page modifications, firmware application, legacy force mode, 10M GPHY enablement, ALDPS disabling, and EEE configuration. The common 2.5G/5G-family paths reuse `rtl8125_config_eee_phy()` or `rtl8125_common_config_eee_phy()` depending on the chip generation.

## Dependencies

- Linux PHY APIs from `<linux/phy.h>`, including normal, paged, and MMD register access; MDIO bus locking; and PHY logging.
- Delay APIs from `<linux/delay.h>` for ALDPS/firmware timing waits in some configuration paths.
- `r8169.h` for `struct rtl8169_private`, `enum mac_version`, `r8169_apply_firmware()`, `rtl8168d_efuse_read()`, and `rtl8168h_2_get_adc_bias_ioffset()`.
- Main-driver hardware state, especially selected firmware, OCP state, and MAC revision classification.
- Realtek-specific register pages, vendor parameters, and magic values embedded directly in the per-chip routines.

## Integration Points

- The only cross-file entry point in this file is `r8169_hw_phy_config()`, consumed by `rtl8169_init_phy()` in `r8169_main.c`.
- Firmware application is delegated back into the main driver through `r8169_apply_firmware(tp)`, so PHY configuration depends on probe-selected firmware state.
- Efuse and ADC-bias helpers are implemented outside this file but are used to select or compute PHY values for certain RTL8168D/H variants.
- PHY settings interact with phylib negotiation, EEE advertisement, link stability, auto speed-down, ALDPS, and low-power behavior configured elsewhere in the driver.

## Risks

- The dispatch table must stay aligned with `enum mac_version`. A missing or wrong entry can silently skip required PHY programming or apply an incompatible sequence.
- Many sequences are fixed vendor register writes with little local validation. Typos in page, register, mask, or value constants can cause link instability that only appears on specific revisions or cable/link modes.
- PHY page selection must be restored correctly. Helpers generally save and restore pages, but direct `phy_write(phydev, 0x1f, ...)` sequences rely on later writes returning to page zero.
- Firmware timing and readiness checks are chip-sensitive. Applying firmware too early or skipping ALDPS disable delays may leave PHY RAM code or low-power logic inconsistent.
- EEE and ALDPS tuning affects interoperability and power. A change that improves one generation may break 10M/100M/1G/2.5G negotiation on another.
- Some helper reads return `int` but are tested as bitfields; negative read errors could be misinterpreted if not handled in future edits.

## Test/Build Signals

- Build signals are successful compilation with `r8169_main.c` and `r8169.h`, with all referenced `enum mac_version` values and external helpers available.
- Runtime probe/open should call `phy_init_hw()` followed by `r8169_hw_phy_config()` without PHY register access errors or firmware readiness warnings.
- Link tests should cover autonegotiation at supported speeds for affected families, including 10M behavior, bad-cable tolerance, 1G/2.5G/5G paths where available, and link down/up cycling.
- EEE tests should validate advertised EEE modes, TX LPI behavior, wake from low-power states, and no link drop under idle transitions.
- Regression signals include absence of `phydev_warn(... "chipset not ready for firmware")`, no repeated link flaps, no suspend/resume link loss, and stable behavior after `ethtool --set-eee` changes.
