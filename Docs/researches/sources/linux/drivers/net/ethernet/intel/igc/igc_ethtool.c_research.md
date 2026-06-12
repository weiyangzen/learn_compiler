# Research: sources/linux/drivers/net/ethernet/intel/igc/igc_ethtool.c

## Purpose
`igc_ethtool.c` implements the igc driver's ethtool surface. It exposes driver info, register dumps, WoL, message levels, link state and link settings, EEPROM access, ring sizing, pause parameters, statistics, interrupt coalescing, RX classification, RSS indirection and hash fields, channels, timestamping, private flags, EEE, MAC Merge/MM, and self-tests.

## Important APIs/Data Structures
The central integration object is the static `struct ethtool_ops igc_ethtool_ops`, installed by `igc_ethtool_set_ops()`. Static tables `igc_gstrings_stats[]`, `igc_gstrings_net_stats[]`, `igc_gstrings_test[]`, and `igc_priv_flags_strings[]` define exported string sets and statistic offsets.

Important feature clusters include register dumping (`igc_ethtool_get_regs`), EEPROM access (`igc_ethtool_get_eeprom`, `igc_ethtool_set_eeprom`), ring parameters (`igc_ethtool_get_ringparam`, `igc_ethtool_set_ringparam`), pause/coalesce (`igc_ethtool_set_pauseparam`, `igc_ethtool_set_coalesce`), RX NFC rules (`igc_ethtool_add_nfc_rule`, `igc_ethtool_del_nfc_rule`), RSS (`igc_write_rss_indir_tbl`, `igc_ethtool_set_rxfh`), link settings (`igc_ethtool_get_link_ksettings`, `igc_ethtool_set_link_ksettings`), EEE (`igc_ethtool_get_eee`, `igc_ethtool_set_eee`), MM (`igc_ethtool_get_mm`, `igc_ethtool_set_mm`, `igc_ethtool_get_mm_stats`), and diagnostics (`igc_ethtool_diag_test`).

## Control Flow
Most handlers translate ethtool requests into adapter fields and register operations. Mutating paths commonly validate user input, acquire reset serialization with `__IGC_RESETTING` where necessary, update adapter or hardware state, and then reset, reinitialize queues, or reprogram registers.

`igc_ethtool_set_ringparam()` clamps and aligns requested descriptor counts, allocates temporary ring resources while the interface is down, swaps resources into existing ring structs, and restarts the adapter. RX classification insertion validates feature support, flow type, masks, rule location, action queue, duplicate filters, and then delegates hardware rule programming to NFC helpers. Self-tests split online/offline behavior: offline tests power the PHY, test link, close or reset, run register and EEPROM diagnostics, reset between phases, and reopen if needed.

## Dependencies
The file includes Linux VLAN, runtime PM, and MDIO headers plus `igc.h`, `igc_diag.h`, and `igc_tsn.h`. It depends heavily on `struct igc_adapter`, `struct igc_hw`, ring setup/free helpers, reset/open/close helpers, NFC helpers, PTP clock state, PHY read operations, TSN/MM helpers, and register access macros.

## Integration Points
This is the user-space management gateway for the driver through ethtool. It integrates with kernel ethtool core callbacks, netdev stats, PCI device identity, runtime power state, NVM operations initialized by hardware setup, queue/ring resources, RSS hardware tables, TSN offload state, PTP timestamping, and diagnostic helpers in `igc_diag.c`.

## Risks
Many operations are live hardware mutations. EEPROM writes can corrupt NVM if magic validation, partial-word preservation, checksum update, or flash presence handling is wrong. Ring resizing must avoid losing ISR ring pointers and must recover after allocation failures. RSS UDP hashing can reorder fragmented traffic, which the code logs. NFC rule conversion must match hardware filter limitations. Several operations rely on proper reset serialization; missed locking can race with link changes, queue changes, or TSN reconfiguration.

## Test/Build Signals
Build signals include compatibility with current ethtool callback signatures such as `ethtool_rxfh_param`, `ethtool_keee`, and MM callbacks. Runtime validation comes from `ethtool -i`, `-d`, `-S`, `-c/-C`, `-g/-G`, `-a/-A`, `-k`-adjacent feature behavior, `-n/-N`, `-x/-X`, channel changes, EEE changes, MM operations, link-mode changes, WoL settings, and `ethtool -t` online/offline diagnostics.
