# Research: sources/linux/drivers/net/wireless/broadcom/brcm80211/brcmsmac/phy/phytbl_lcn.h

## Purpose
This header exposes LCN-PHY table descriptor arrays, descriptor sizes, switch-control descriptor variants, and TX gain table entry definitions to LCN PHY code.

## Important APIs/Data Structures
- Declares `dot11lcnphytbl_rx_gain_info_rev0`, `dot11lcnphytbl_rx_gain_info_2G_rev2`, `dot11lcnphytbl_rx_gain_info_5G_rev2`, and external-LNA RX-gain descriptor arrays.
- Declares size constants for revision-0, 2 GHz revision-2, and 5 GHz revision-2 RX gain descriptor sets.
- Declares base `dot11lcnphytbl_info_rev0` and `dot11lcnphytbl_info_sz_rev0`.
- Declares BCM4313 switch-control descriptor variants.
- Defines `struct lcnphy_tx_gain_tbl_entry` with `gm`, `pga`, `pad`, `dac`, and `bb_mult` fields.
- Declares 2 GHz, 2 GHz external-PA, and 5 GHz TX gain tables.

## Control Flow
The header has no runtime control flow. It defines one small data structure and extern declarations for data supplied by `phytbl_lcn.c`.

## Dependencies
- Includes `<types.h>` for integer aliases.
- Includes `phy_int.h` for `struct phytbl_info`.
- Depends on `phytbl_lcn.c` to define the declared data.

## Integration Points
- Included by LCN PHY implementation code that loads PHY tables and chooses TX gain entries.
- Provides the typed contract between table data and runtime table loader code.
- The `lcnphy_tx_gain_tbl_entry` shape is shared by all exported LCN TX gain tables.

## Risks
- The declared `dot11lcn_sw_ctrl_tbl_info_4313_epa_combo` symbol is not defined in `phytbl_lcn.c` in this subset, while related `bt_epa` and `epa` descriptors are defined.
- The split-line declaration for `dot11lcnphy_2GHz_extPA_gaintable_rev0` is valid C but visually easy to misread during maintenance.
- The header exposes descriptor arrays without their lengths for the external-LNA RX-gain variants, so callers must know or avoid direct count-based iteration unless they use another source of size.

## Test/Build Signals
- Compile and link checks are the main signals: type mismatches or missing extern definitions will be caught when LCN PHY users are built.
- Runtime validation depends on LCN table-loading and gain-selection paths using the declared descriptors and gain tables.
