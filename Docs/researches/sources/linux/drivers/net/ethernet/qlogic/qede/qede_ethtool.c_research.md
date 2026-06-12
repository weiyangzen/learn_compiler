# Research: sources/linux/drivers/net/ethernet/qlogic/qede/qede_ethtool.c

## Purpose

`qede_ethtool.c` implements QEDE's ethtool interface. It exposes driver info, link settings, statistics, private flags, Wake-on-LAN, message level, coalescing, rings, pause, registers, MTU, channels, RSS, RX flow classification, self-tests, tunables, EEE, FEC, module EEPROM, firmware flashing, debug dumps, and per-queue coalescing.

The file maps Linux ethtool operations to QEDE state and QED core operations, with separate operation tables for PF and VF devices.

## Important APIs and Data Structures

- Operation tables: `qede_ethtool_ops` for PFs and `qede_vf_ethtool_ops` for VFs, installed by `qede_set_ethtool_ops()`.
- Statistics metadata arrays: `qede_rqstats_arr`, `qede_tqstats_arr`, `qede_stats_arr`, `qede_private_arr`, and `qede_tests_str_arr`.
- Link and speed helpers: forced-speed maps initialized by `qede_forced_speed_maps_init()`, `qede_get_link_ksettings()`, and `qede_set_link_ksettings()`.
- Configuration operations include `qede_set_coalesce()`, `qede_set_per_coalesce()`, `qede_set_ringparam()`, `qede_change_mtu()`, `qede_set_channels()`, `qede_set_rxfh()`, `qede_set_rxfh_fields()`, `qede_set_rxnfc()`, `qede_set_eee()`, and `qede_set_fecparam()`.
- Diagnostics include register access, offline/online self-test helpers, module EEPROM reads, NVM/GRC dump command state in `edev->dump_info`, and firmware flashing.

## Control Flow

At device setup, `qede_set_ethtool_ops()` selects PF or VF ethtool callbacks based on `IS_VF(edev)`. PFs get the full feature set, while VFs omit operations that require PF-only hardware control, such as pause, WoL, module EEPROM, EEE, FEC, flash, and debug dump access.

Stats flow is table driven. String callbacks emit queue and device-stat names after filtering PF-only or chip-family-specific counters. Data callbacks call `qede_fill_by_demand_stats()`, copy queue counters from fastpath structures, and copy device counters from `edev->stats` using stored offsets.

Configuration flows validate ethtool arguments, update QEDE cached state, and call QED core operations. Some changes are live updates when the interface is open, while others use `qede_reload()` to restart the interface with new rings, channels, MTU, private flags, or feature-dependent state.

RSS and RX classification bridge to `qede_filter.c`. RSS key/table/hash-field changes update `edev->rss_*` state and push a vport update if open. RX NFC commands call `qede_add_cls_rule()`, `qede_delete_flow_filter()`, and query helpers.

Self-test flow stops normal networking, runs loopback traffic when requested, performs online QED self-tests, then restores NAPI/interrupts and link mode. Dump flow is stateful: `set_dump` first selects a command and optional arguments, `get_dump_flag` reports length, and `get_dump_data` collects NVM config or all-data GRC dump before clearing the command state.

## Dependencies

- Linux headers: netdevice, etherdevice, ethtool, PCI, capabilities, vmalloc, string helpers, and phylink.
- QEDE private state from `qede.h` and PTP helpers from `qede_ptp.h`.
- QED core ops: common, link, self-test, coalescing, LED, flash, module, EEE, FEC, NVM config, debug dump, and vport update callbacks.
- Filter/aRFS helpers declared in `qede.h` and implemented in `qede_filter.c`.
- Kernel ethtool APIs including `ethtool_forced_speed_maps_init()`, RX flow rule helpers, RSS structures, and per-queue coalescing callbacks.

## Integration Points

- Netdev ethtool entry point is `dev->ethtool_ops`.
- Link settings integrate with QED link params/state/capabilities and kernel link mode bitmaps.
- Channel and ring settings feed QEDE reload and fastpath allocation code.
- RSS and RX NFC operations integrate with vport update and aRFS/filter programming.
- Debug dump operations call QED common debug APIs, especially `dbg_all_data_size()` and `dbg_all_data()`.
- PTP timestamp capability reporting delegates to `qede_ptp_get_ts_info()`.

## Risks

- PF and VF operation tables must remain feature-appropriate; exposing PF-only hardware operations on VFs would fail or violate ownership.
- Several setters mutate cached state before live hardware update or reload; failed reload/update paths can leave state needing careful recovery.
- Statistics offsets depend on `struct qede_stats` layout and chip filtering; incorrect offsets would expose wrong counters.
- Channel changes must be divisible by the number of hardware functions and preserve at least one RX and TX path.
- RSS configuration is rejected on 100G multi-hwfn devices; callers must handle `-EOPNOTSUPP`.
- Dump command state is multi-call and stored in `edev->dump_info`, so invalid sequencing or concurrent access can produce `-EINVAL`.

## Test and Build Signals

- Build coverage should include PF and VF builds, PTP, RX NFC, and current ethtool API signatures.
- Runtime smoke tests: `ethtool -i`, `-S`, `-k/-K`, `-c/-C`, `-g/-G`, `-l/-L`, `-x/-X`, `-n/-N`, `--show-eee/--set-eee`, `--show-fec/--set-fec`, module EEPROM, and debug dump paths where supported.
- Self-test output should populate all `qede_tests_str_arr` entries and set failure bits on errors.
- Coalescing tests should cover global and per-queue paths, including closed-interface rejection for per-queue reads/writes.
- No local unit tests exist; behavior is validated through kernel build and ethtool-driven integration tests.
