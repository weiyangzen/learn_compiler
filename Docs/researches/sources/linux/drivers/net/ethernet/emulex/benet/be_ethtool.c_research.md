# Research: sources/linux/drivers/net/ethernet/emulex/benet/be_ethtool.c

## Purpose

`be_ethtool.c` implements the benet driver's `struct ethtool_ops`. It exposes driver/firmware identity, statistics, coalescing, ring/channel settings, pause parameters, physical identification, firmware dumps, wake-on-LAN, self-tests, firmware flashing, EEPROM/VPD reads, RSS hash configuration, transceiver-module information, link settings, message level, and a private hardware-recovery flag to userspace through ethtool.

The file is a translation layer between generic ethtool requests and the firmware command helpers in `be_cmds.c`.

## Important APIs/Data Structures

- `struct be_ethtool_stat` describes one exported counter name, source type, field size, and offset.
- `et_stats`, `et_rx_stats`, and `et_tx_stats` map adapter-wide, per-RX-queue, and per-TX-queue statistics from driver stats structures to ethtool output strings and values.
- `et_self_tests` defines the five test result slots: MAC loopback, PHY loopback, external loopback, DDR DMA, and link.
- Core ethtool callbacks include `be_get_drvinfo()`, `be_get_ethtool_stats()`, `be_get_stat_strings()`, `be_get_sset_count()`, `be_get_link_ksettings()`, `be_get_channels()`, `be_set_channels()`, `be_get_rxfh()`, `be_set_rxfh()`, `be_get_rxfh_fields()`, and `be_set_rxfh_fields()`.
- Command-backed feature callbacks include `be_get_pauseparam()`, `be_set_pauseparam()`, `be_set_phys_id()`, `be_set_dump()`, `be_get_dump_flag()`, `be_get_dump_data()`, `be_get_wol()`, `be_set_wol()`, `be_self_test()`, `be_do_flash()`, `be_read_eeprom()`, `be_get_module_info()`, and `be_get_module_eeprom()`.
- `be_ethtool_ops` publishes the callback table, including the supported coalescing parameter mask.

## Control Flow

Statistics flow is table-driven. `be_get_stat_strings()` emits fixed adapter-wide names, then per-RX and per-TX names prefixed with queue indexes. `be_get_sset_count()` computes the matching count from active queue counts. `be_get_ethtool_stats()` reads adapter-wide counters by offset, then iterates RX and TX queues, using `u64_stats_fetch_begin/retry()` around 64-bit fields that can be updated concurrently.

Link settings flow uses cached PHY information when possible. If `adapter->phy.link_speed` is negative, `be_get_link_ksettings()` queries firmware link status and PHY info, queries cable type, converts firmware-supported speed bitmaps into ethtool legacy link-mode bits, derives port type/autoneg/advertising, caches those values, then writes them into modern `ethtool_link_ksettings`.

RSS flow has two layers. `be_get_rxfh_fields()` and `be_set_rxfh_fields()` manage which packet fields participate in hashing per flow type, with BE-family restrictions for UDP L4 hashing. `be_get_rxfh()` and `be_set_rxfh()` expose the indirection table and Toeplitz key, translating ethtool queue indexes into firmware RSS IDs before calling `be_cmd_rss_config()`.

Diagnostic flow uses command helpers. Offline self-tests enable loopback mode, run firmware loopback tests, restore loopback mode, run DDR DMA tests on non-Lancer adapters, then poll link state. Firmware dump callbacks either use Lancer object-file reads or BEx/Skyhawk FAT dump commands. Firmware flashing passes the named image to the driver firmware loader. Beacon identification saves current beacon state on `ETHTOOL_ID_ACTIVE`, toggles it on `ON/OFF`, and restores it on `INACTIVE`.

Configuration flow validates ethtool inputs before firmware or driver reconfiguration. Coalescing updates adaptive interrupt coalescing state and, for Skyhawk with AIC disabled, forces EQ delay programming. Channel changes reject unsupported RX/TX combinations, update configured IRQ counts, then call `be_update_queues()`. WOL rejects non-magic modes, allocates a DMA command buffer, programs the magic MAC, updates PCI wake states, and caches `wol_en`.

## Dependencies

- Local headers: `be.h` for adapter state, queue iterators, stats accessors, chip predicates, queue update helpers, and constants; `be_cmds.h` for firmware command helpers and command constants.
- Linux ethtool API: `struct ethtool_ops`, link ksettings, RSS parameters, dump/eeprom/module structures, coalesce/channel structures, self-test flags, and link-mode conversion helpers.
- Linux network/PCI/DMA APIs: `netdev_priv()`, `netif_carrier_ok()`, `pci_name()`, `pci_enable_wake()`, DMA coherent allocation, `u64_stats` synchronization, and kernel logging.
- Firmware command dependencies are extensive: link/PHY/cable queries, flow-control commands, beacon commands, dump/object reads, WOL command, loopback/DDR tests, SEEPROM reads, RSS programming, transceiver page reads, and firmware logging commands.

## Integration Points

- The netdev setup code attaches `be_ethtool_ops` to the network device so userspace ethtool calls enter this file.
- `be_cmds.c` is the primary integration target for command-backed operations; this file converts command status with `be_cmd_status()` where userspace expects Linux errno values.
- Queue-management code is integrated through `be_update_queues()`, `be_max_qp_irqs()`, `be_max_rx_irqs()`, and `be_max_tx_irqs()` during channel changes.
- Runtime stats producers in RX/TX paths and firmware stats parsing populate the structures exported by `be_get_ethtool_stats()`.
- PCI power management is integrated through WOL enable/disable.
- Firmware dump and VPD paths integrate with Lancer object storage paths and legacy SEEPROM/FAT mechanisms.

## Risks

- Statistics tables rely on structure offsets and comments about field order; moving `rx_bytes`, `rx_pkts`, or `tx_compl` without updating table assumptions will misreport counters.
- `be_get_module_eeprom()` advances the destination pointer by `PAGE_DATA_LEN - begin` after the first page read. That matches page-boundary logic but is easy to break if offsets or lengths are changed.
- RSS setters update cached `rss_queue` entries while building the firmware table; a later command failure could leave partial cache changes for the indirection indexes already processed.
- Self-tests manipulate loopback state and depend on firmware completions; failures during restoration could leave loopback mode or test status confusing to users.
- Link setting conversion uses legacy ethtool bitmaps before converting to link modes; adding new PHY speeds requires updating conversion logic and port typing together.
- Several operations are privilege- or chip-family-gated. Missing checks can expose unsupported operations, while overly strict checks can hide valid PF/VF capabilities.
- Firmware dump and EEPROM reads allocate DMA memory and copy user-requested lengths from firmware buffers; offset/length validation depends on ethtool core and local page/file-size logic.

## Test/Build Signals

- Build validation should catch ethtool callback signature drift, especially modern coalesce, ringparam, rxfh, and link-ksettings signatures.
- Runtime ethtool smoke tests cover most paths: `ethtool -i`, `-S`, `-c/-C`, `-g`, `-a/-A`, `-p`, `-s`-adjacent link display through `get_link_ksettings`, `-l/-L`, `-x/-X`, `-n/-N` RSS hash fields, `-e`, `-m`, `-d/-w/-W`, `-s wol`, `-t`, and firmware flash.
- Error signals include `-EOPNOTSUPP` for unsupported chip/privilege combinations, `-EINVAL` for invalid RSS/channel/coalesce/self-test inputs, firmware-command status translations, and kernel logs from command failures.
- No standalone unit tests are present in the listed file; coverage is through kernel build, ethtool userspace exercise, and hardware-backed command execution.
