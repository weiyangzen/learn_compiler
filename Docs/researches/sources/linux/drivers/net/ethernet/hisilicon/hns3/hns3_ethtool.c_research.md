# Research: sources/linux/drivers/net/ethernet/hisilicon/hns3/hns3_ethtool.c

## Purpose

`hns3_ethtool.c` implements ethtool support for HNS3 netdevs. It exposes driver information, queue statistics, self-tests, ring parameters, pause/link/RSS/RXNFC settings, resets, channels, interrupt coalescing, register dumps, LED identification, message levels, FEC, module EEPROM, private flags, tunables, timestamp info, link extended state, WOL, and the PF/VF ethtool operation tables.

## Important APIs/data structures

- `hns3_txq_stats[]` and `hns3_rxq_stats[]` define per-queue ethtool statistic names and offsets into `struct hns3_enet_ring.stats`.
- Loopback/selftest helpers include `hns3_lp_setup()`, `hns3_lp_up()`, `hns3_lp_down()`, `hns3_lp_run_test()`, `hns3_selftest_prepare()`, `hns3_selftest_restore()`, and `hns3_self_test()`.
- Stats and string APIs include `hns3_get_sset_count()`, `hns3_get_strings()`, `hns3_get_stats_tqps()`, and `hns3_get_stats()`.
- Link and media APIs include `hns3_get_drvinfo()`, `hns3_get_link()`, `hns3_get_link_ksettings()`, `hns3_set_link_ksettings()`, `hns3_nway_reset()`, module EEPROM handlers, FEC handlers, timestamp info, and link extended state mapping.
- Ring/channel APIs include `hns3_get_ringparam()`, `hns3_set_ringparam()`, `hns3_backup_ringparam()`, `hns3_check_ringparam()`, `hns3_change_all_ring_bd_num()`, `hns3_change_rx_buf_len()`, `hns3_set_tx_push()`, `hns3_get_channels()`, and the exported `hns3_set_channels()` from `hns3_enet.c`.
- Coalescing APIs include validation for GL/RL/QL/CQE modes, `hns3_get_coalesce()`, `hns3_set_coalesce_per_queue()`, and `hns3_set_coalesce()`.
- RSS/RXNFC APIs include `hns3_get_rss_key_size()`, `hns3_get_rss_indir_size()`, `hns3_get_rss()`, `hns3_set_rss()`, RSS tuple field get/set, and flow director rule get/set wrappers.
- `hns3vf_ethtool_ops` and `hns3_ethtool_ops` are the VF and PF operation tables. `hns3_ethtool_set_ops()` selects between them based on `HNAE3_SUPPORT_VF`.

## Control flow

Ettool string/count/stat flows first combine local per-TQP counters with hardware counters provided by HNAE3 AE ops. For stats, the driver refuses reset-in-progress reads, asks hardware to update stats, emits all TX ring counters, emits all RX ring counters, and then appends AE-provided MAC/misc stats.

Offline selftest first initializes all loopback result slots to an unexecuted error value. It rejects reset-in-progress and non-offline requests. External loopback is handled separately using `hns3_external_lb_prepare()` and restore. Internal loopbacks stop the interface if needed, disable VLAN filtering, halt autoneg, set TESTING, enable each supported loopback mode, inject one patterned SKB through `hns3_nic_net_xmit()`, polls RX rings with a loopback validation callback, disables loopback, and restores normal state.

Ringparam changes validate pending counts and RX buffer size, update TX push state, align descriptor counts to hardware multiples, back up current ring structures, stop the netdev if running, update descriptor counts and RX buffer length, reinitialize all rings, and either finalize old rings or restore the backup on failure. The interface is reopened if it was running.

Coalescing changes validate CQE support, GL range/rounding, RL symmetry/range/rounding, and QL support/range. The selected global settings are copied into private defaults and then pushed to every queue's TX/RX vectors through the register-write helpers from `hns3_enet.c`. CQ-period mode is updated through `hns3_cq_period_mode_init()`.

Most hardware-specific ethtool operations are thin wrappers over `hns3_get_ops(handle)`: pause, link settings, RSS, flow director, resets, registers, LED, FEC, module EEPROM, WOL, link diagnosis, and PHY/MAC autoneg. Capability and hardware-version checks gate unsupported operations before calling the AE layer.

## Dependencies

- Linux ethtool core structures and operation callbacks, including newer kernel-specific coalesce/ring/TS info parameter structures.
- Linux PHY/SFP helpers for copper PHY settings, autoneg restart, and module ID constants.
- `hns3_enet.h` for private/ring structs, state bits, ring constants, coalescing helpers, reset/channel/ring cleanup APIs, and TX/RX cleanup/xmit functions.
- `hns3_ethtool.h` for small metadata structs used by stats, SFP probing, private flags, link extended state mapping, and ringparam snapshots.
- HNAE3 AE ops and capability bits for almost every hardware action.

## Integration points

- `hns3_client_init()` calls `hns3_ethtool_set_ops()` to attach either PF or VF ethtool operations to the netdev.
- Selftest and ringparam paths call back into `hns3_enet.c` for netdev stop/open, ring reset/init/fini, TX xmit, TX/RX cleanup, and external loopback prepare/restore.
- Coalescing paths update both software state in `hns3_nic_priv`/vectors and hardware vector registers through exported HNS3 coalescing functions.
- RSS, RXNFC, link, reset, module, FEC, WOL, and diagnostics are delegated to the lower AE ops layer, making this file a user-facing adapter between ethtool and device-specific firmware/hardware code.
- PF operation table exposes selftest, pause, link setting writes, nway reset, LED, FEC, module EEPROM, TS info, link extended state, and WOL. VF table exposes the reduced subset appropriate for virtual functions.

## Risks

- Ringparam rollback copies whole `struct hns3_enet_ring` objects and selectively finalizes old or restored rings. Changes to ring ownership fields can make shallow copies unsafe.
- Selftest uses live driver rings and normal xmit/RX cleanup logic while mutating loopback, VLAN filter, autoneg, and DOWN/TESTING state. Reset interactions must stay guarded.
- Coalescing values have hardware-version-specific units and rounding. Incorrect validation can program unsupported GL/RL/QL/CQE modes.
- Stats offsets depend on `struct hns3_enet_ring` and `struct ring_stats` layouts. Reordering stats without updating names or offsets can misreport ethtool counters.
- Many methods assume AE ops are present only after checking function pointers. Missing checks would convert unsupported hardware into NULL dereferences.
- PF/VF operation differences are security and capability boundaries; adding PF-only operations to VF ops can expose unsupported or unsafe controls.

## Test/build signals

- Build signals include successful compilation against the kernel ethtool API version, especially `supported_coalesce_params`, `supported_ring_params`, `kernel_ethtool_*` structures, and FEC/module constants.
- User-visible smoke tests include `ethtool -i`, `ethtool -S`, `ethtool -g/-G`, `ethtool -c/-C`, `ethtool -l/-L`, `ethtool -k/-K`, RSS get/set, RXNFC rule get/set, and reset requests.
- PF-specific validation should cover offline selftest, external loopback when supported, pause settings, link settings, nway reset, FEC get/set/stats, module info/eeprom, WOL, physical ID, and link extended state while link is down.
- Regression tests should include reset-in-progress rejection, ringparam failure rollback, unsupported capability paths returning `-EOPNOTSUPP`, VF operation restrictions, and coalesce rounding/range errors.
