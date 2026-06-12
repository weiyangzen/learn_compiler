# Research: sources/linux/drivers/net/ethernet/freescale/gianfar_ethtool.c

## Purpose

`gianfar_ethtool.c` implements the ethtool interface for the Gianfar/eTSEC Ethernet driver. It exposes driver info, register dumps, statistics, interrupt coalescing, ring sizing, pause settings, message levels, wake-on-LAN options, Rx classifier rules, receive hash-field selection, hardware timestamp capabilities, and PHY link settings.

The file is also the user-facing reconfiguration layer for parts of the core driver. Several ethtool setters serialize against `GFAR_RESETTING` and call `stop_gfar()`, `startup_gfar()`, or `gfar_mac_reset()` so hardware and descriptor rings are rebuilt consistently.

## Important APIs/Data Structures

- `const struct ethtool_ops gfar_ethtool_ops`: the exported callback table installed by `gianfar.c`.
- `stat_gstrings`: ethtool statistic names for software `gfar_extra_stats` plus optional hardware RMON counters.
- Coalescing helpers:
  - `gfar_usecs2ticks()` and `gfar_ticks2usecs()` convert ethtool microseconds to controller timer ticks based on current PHY speed.
  - `gfar_gcoalesce()` and `gfar_scoalesce()` expose and update per-queue interrupt coalescing settings.
- Ring/pause/feature callbacks:
  - `gfar_gringparam()`/`gfar_sringparam()` expose ring sizes and rebuild rings after size changes.
  - `gfar_gpauseparam()`/`gfar_spauseparam()` expose and update pause negotiation/manual pause bits.
  - `gfar_set_features()` handles checksum/VLAN/Rx checksum feature toggles for the netdev core.
- WoL callbacks under `CONFIG_PM`: `gfar_get_wol()` and `gfar_set_wol()` map ethtool `WAKE_MAGIC`/`WAKE_UCAST` to driver `GFAR_WOL_*` bits.
- Rx classifier/filer support:
  - `gfar_add_cls()`, `gfar_del_cls()`, `gfar_get_cls()`, `gfar_get_cls_all()`, `gfar_set_nfc()`, and `gfar_get_nfc()` manage the software list of ethtool classifier rules.
  - `gfar_convert_to_filer()`, `gfar_process_filer_changes()`, and `gfar_write_filer_table()` translate sorted ethtool flow specs into hardware filer entries.
  - `gfar_set_attribute()`, `gfar_set_parse_bits()`, `gfar_set_basic_ip()`, `gfar_set_user_ip()`, and `gfar_set_ether()` build individual match/mask entries.
  - `gfar_set_rxfh_fields()` and `gfar_ethflow_to_filer_table()` program filer hash rules for selected packet fields.
- Timestamp info:
  - `gfar_get_ts_info()` reports software-only timestamping without timer hardware, or Tx/Rx hardware timestamp support and PHC index when an `fsl,etsec-ptp` platform device is found.

## Control Flow

Statistics flow starts with ethtool requesting strings/counts/stats. `gfar_sset_count()` returns the stat count based on RMON capability, `gfar_gstrings()` emits matching labels, and `gfar_fill_stats()` reads atomic software counters first, then reads hardware RMON registers when present.

Coalescing gets current queue-zero settings with `gfar_gcoalesce()`. Setting coalescing validates hardware capability, PHY presence, usec/frame bounds, and then serializes through `GFAR_RESETTING`. It updates every Rx and Tx queue's coalescing enable flag and `rxic`/`txic` value. If the interface is up it stops and restarts the driver; otherwise it resets/reprograms the MAC.

Ring size changes follow a similar disruptive path. `gfar_sringparam()` rejects sizes above maximum and sizes that are not powers of two, locks `GFAR_RESETTING`, stops the device when up, updates every queue's ring size, and restarts the device when needed.

Pause settings are split between PHY advertisement and direct MAC programming. `gfar_spauseparam()` validates pause settings with PHY helpers, updates the driver's pause flags and PHY asymmetric pause advertisement, and when autonegotiation is disabled writes MACCFG1 flow-control bits immediately.

Feature changes enter through `gfar_set_features()`. Only VLAN Tx/Rx and Rx checksum changes require action. The function updates `dev->features`, then either restarts the running device or resets the MAC while down so Rx FCB use, VLAN parsing, and checksum settings are reflected in hardware.

Rx classifier insertion enters `gfar_set_nfc()` with `ETHTOOL_SRXCLSRLINS`. The code validates queue/drop target and location, locks `rx_queue_access`, allocates a container, inverts ethtool masks to hardware-oriented masks, checks limited capability warnings, inserts the rule ordered by `location`, then calls `gfar_process_filer_changes()` to rebuild and write the complete filer table. Deletion removes the list item and rebuilds the table. Get operations read back one rule or all locations from the list, inverting masks back before returning a rule to userspace.

Filer conversion starts at `gfar_convert_to_filer()`. It handles optional VLAN extension, then supports TCP/UDP/SCTP IPv4, raw IPv4, and Ethernet flow types. It emits parse-bit entries, field match entries, optional VLAN ID/priority entries, queue selection or reject flags, and cluster markers for multi-entry rules. `gfar_write_filer_table()` writes populated entries, fills unused hardware slots with fall-throughs, and makes the last entry default accept.

Receive hash-field changes enter `gfar_set_rxfh_fields()`, which rebuilds a section of the filer table around existing parse clusters for supported TCP/UDP IPv4/IPv6 classes. `ethflow_to_filer_rules()` emits hash rules for destination MAC, VLAN, source/destination IP, L4 protocol, and source/destination L4 ports based on `RXH_*` bits.

Timestamp reporting uses `gfar_get_ts_info()`. Without timer capability it reports Tx software timestamping only. With timer capability it looks for the QorIQ PTP platform device, returns its PHC index if available, and advertises raw hardware timestamping plus Tx on/off and Rx all/none filters.

## Dependencies

- Shared driver definitions from `gianfar.h`: private state, queue structs, register layout, ring limits, coalescing macros, feature flags, filer constants, stats lengths, lifecycle functions, and `gfar_ethtool_ops` declaration.
- Linux ethtool APIs: `struct ethtool_ops`, coalesce/ring/pause/stats/nfc/rxfh/ts-info structures, flow type constants, `RXH_*` hash flags, `RX_CLS_FLOW_DISC`, and link ksettings helpers.
- Linux netdev/PHY APIs: netdev feature flags, `phy_validate_pause()`, `phy_set_asym_pause()`, `phy_ethtool_get_link_ksettings()`, and `phy_ethtool_set_link_ksettings()`.
- Linux OF/platform/PTP APIs for timestamp info: `of_find_compatible_node()`, `of_find_device_by_node()`, `platform_get_drvdata()`, and `struct ptp_qoriq`.
- Kernel synchronization and allocation APIs: `mutex_lock()`, `test_and_set_bit_lock()`, `kzalloc_obj()`, `kmalloc_obj()`, `kmalloc_array()`, lists, and atomics.

## Integration Points

- `gianfar.c` installs `gfar_ethtool_ops` during probe, initializes fields that these callbacks expose, and provides `stop_gfar()`, `startup_gfar()`, and `gfar_mac_reset()` for reconfiguration.
- Classifier code shares `priv->rx_list`, `priv->rx_queue_access`, `priv->cur_filer_idx`, `priv->ftp_rqfcr`, and `priv->ftp_rqfpr` with the core driver and PM WoL filer paths.
- Coalescing setters update `rx_queue[i]->rxic`/`rxcoalescing` and `tx_queue[i]->txic`/`txcoalescing`; core reset/start code later writes these to hardware.
- Pause setters update driver pause flags consumed by `gfar_get_flowctrl_cfg()` and link adjustment in `gianfar.c`.
- WoL setters update `priv->wol_opts`; suspend/resume in `gianfar.c` consumes those bits to choose magic-packet or filer-unicast wake behavior.
- Timestamp info aligns with timestamp enable/disable callbacks in `gianfar.c`, which use `FSL_GIANFAR_DEV_HAS_TIMER` and `hwts_rx_en`/`hwts_tx_en`.

## Risks

- `gfar_usecs2ticks()` and `gfar_ticks2usecs()` depend on `dev->phydev` and current speed. Coalescing requests before PHY attachment return `-ENODEV`; speed changes can make displayed usecs differ from previously programmed ticks.
- Ring sizes must be powers of two because the core ring code masks with `size - 1`; `gfar_sringparam()` enforces this, and any bypass would be unsafe.
- Classifier mask inversion is easy to misread: ethtool masks are inverted on insertion and inverted again on readback. New classifier logic must preserve that convention.
- `gfar_process_filer_changes()` rebuilds the entire hardware table from the software list; partial write failures or missed list rollback can desynchronize user-visible rules and hardware behavior.
- Filer capacity is bounded by `MAX_FILER_IDX` and `MAX_FILER_CACHE_IDX`; multi-entry clustered rules can exhaust space even when the user perceives few logical rules.
- `gfar_ethflow_to_filer_table()` rewrites rule clusters around parse rules and supports only selected TCP/UDP IPv4/IPv6 classes. Unsupported classes fail with `-EINVAL`.
- `gfar_check_capability()` warns about unsupported user data, VLAN ethertype, and non-IPv4 user IP but still returns success. Users may think a requested match is fully enforced when some fields are ignored.
- Several setters restart the device while holding reset serialization. Interactions with concurrent link callbacks, classifier changes, and suspend/resume need care.

## Test/Build Signals

- Build coverage should include `CONFIG_PM` to compile WoL callbacks and without it to verify the ethtool table omits them correctly.
- Ettool smoke tests should cover `-i`, `-d`, `-S`, `-c/-C`, `-g/-G`, `-a/-A`, `-s`/link ksettings, `-k/-K` for checksum/VLAN toggles, `-n/-N` classifier operations, and timestamp info reporting.
- Runtime tests should confirm that coalescing/ring/feature changes work both while the interface is up and while it is down.
- Classifier tests should insert ordered rules, reject duplicate locations, reject out-of-range queues/locations, delete existing and missing rules, list all rule locations, and verify drop versus queue steering behavior.
- Hash-field tests should exercise supported TCP/UDP IPv4/IPv6 flow types and unsupported flow types.
- Timestamp tests should compare behavior on hardware with and without `FSL_GIANFAR_DEV_HAS_TIMER` and with the QorIQ PTP platform device present or absent.
