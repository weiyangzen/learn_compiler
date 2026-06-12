# Research: sources/linux/drivers/net/wireless/intel/iwlwifi/mld/tlc.c

## Purpose
`tlc.c` configures firmware transmit link control/rate scaling for MLD stations and handles TLC firmware notifications. It translates peer and local HT/VHT/HE/EHT/UHR capabilities into firmware TLC commands and updates mac80211 aggregation limits from firmware feedback.

## Important APIs/Data Structures
Public APIs are `iwl_mld_config_tlc_link()`, `iwl_mld_config_tlc()`, `iwl_mld_tlc_update_phy()`, `iwl_mld_handle_tlc_notif()`, and `iwl_mld_send_tlc_dhc()`. Internal helpers fill command flags, chain masks, SGI support, VHT/HE/EHT rate bitmaps, command-version conversions for TLC v4/v5/v6, and per-TID A-MSDU sizes.

## Control Flow
Configuration resolves the link station's firmware ID and channel context/phy ID, computes max channel width, flags, chains, SGI, max MPDU length, and supported-rate tables, converts to the firmware command version if needed, and sends `TLC_MNG_CONFIG_CMD` asynchronously. VIF-wide config iterates active links. PHY update iterates stations on a VIF and reconfigures only link stations already in firmware. Notifications validate station ID, update `last_rate_n_flags` on rate notifications, and update max RC/TID A-MSDU lengths when firmware sends A-MSDU state.

## Dependencies
The file depends on mac80211, `tlc.h`, `hcmd.h`, `sta.h`, `phy.h`, `iface.h`, firmware RS/context/DHC APIs, rate encoding helpers, firmware command version lookup, and wiphy/RCU lock contexts.

## Integration Points
It is called by station add/update flows in `sta.c`, channel/phy update paths, and notification dispatch. `stats.c` reports the last rate stored in `iwl_mld_link_sta`, and mac80211 aggregation recalculation reacts to TLC A-MSDU updates.

## Risks
Capability translation is dense and version-sensitive. Incorrect local/peer MCS intersection can over-advertise rates. Command v4/v5 conversions require exactly one station in `sta_mask`. A-MSDU sizing depends on TX FIFO sizes and active link/LMAC topology.

## Test/Build Signals
No listed KUnit suite directly exercises TLC. Build signals include command version structures and capability macros. Runtime signals are successful async TLC commands, pretty-printed rate notifications, and valid aggregation recalculation without firmware `AMSDU len` warnings.
