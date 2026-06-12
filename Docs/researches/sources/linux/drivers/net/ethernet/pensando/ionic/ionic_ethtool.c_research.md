# Research: sources/linux/drivers/net/ethernet/pensando/ionic/ionic_ethtool.c

## Purpose
`ionic_ethtool.c` implements the Ionic netdev ethtool interface: driver/register information, link mode reporting and configuration, pause/FEC control, interrupt coalescing, ring and channel reconfiguration, RSS configuration, tunables, module EEPROM reads, timestamp capability reporting, stats, and autoneg reset.

## Important APIs/Data Structures
The exported entry point is `ionic_ethtool_set_ops()`, which assigns `ionic_ethtool_ops`. Stats helpers consume `ionic_stats_groups`. Link helpers use `ionic_get_link_ksettings()` and `ionic_set_link_ksettings()`. Configuration callbacks include `ionic_set_pauseparam()`, `ionic_set_fecparam()`, `ionic_set_coalesce()`, `ionic_set_ringparam()`, `ionic_set_channels()`, `ionic_set_rxfh()`, `ionic_set_tunable()`, and `ionic_nway_reset()`. CMB ring support is validated by `ionic_validate_cmb_config()` and toggled by `ionic_cmb_rings_toggle()`. EEPROM reads use `ionic_get_module_eeprom_by_page()` and `ionic_do_module_copy()`.

## Control Flow
Ettool stats requests zero and populate the stats buffer unless firmware reset is active. Driver/register info returns cached firmware and BAR0 dev-info/devcmd words. Link settings are derived from DMA-updated `idev->port_info`, mapping transceiver PIDs to ethtool supported modes, copying supported modes to advertising, adding FEC and pause capabilities, and filling speed/duplex/autoneg from LIF status. Setters serialize firmware port changes with `dev_cmd_lock` and return busy during firmware reset.

Coalescing converts usec values to hardware units, validates range, stores fixed and adaptive-DIM state, and updates live interrupt registers when the LIF is up. Ring and channel setters validate power-of-two descriptor counts, CMB capacity, split-interrupt/XDP constraints, and either update stored values while down or call `ionic_reconfigure_queues()` under `queue_lock` while running. RSS get/set copies the indirection table and key and delegates reprogramming to `ionic_lif_rss_config()`. Module EEPROM reads copy cached SPROM pages from port info with a consistency retry. Timestamp info reports PHC and hardware timestamp filters when PHC state is present, otherwise falls back to generic ethtool.

## Dependencies
The file depends on Linux ethtool, netdevice, SFP/module EEPROM interfaces, PTP timestamping types, Ionic bus/core/LIF/dev/stat headers, firmware port info, queue params, and interrupt coalescing register helpers. Several operations depend on `ionic_lif.c` functions and state bits not defined in this file.

## Integration Points
`ionic_lif.c` calls `ionic_ethtool_set_ops()` when setting up the netdev. Firmware devcmd builders in `ionic_dev.c` perform port autoneg/speed/FEC/pause/state changes. Queue reconfiguration, RSS setup, PHC, stats, CMB, and RX-copybreak state integrate with LIF, TX/RX, stats, and optional PHC objects. Users interact through `ethtool`, netlink ethtool, and devlink-adjacent diagnostics.

## Risks
Link mode mapping must track all transceiver PIDs and ethtool mode constants; unknown PIDs degrade capability reporting. Many setters must reject operations during firmware reset; missing checks could issue devcmds to unavailable firmware. Queue/ring reconfiguration while running is high risk because it reallocates active datapath resources. CMB validation uses BAR length and descriptor math; mistakes can overcommit controller memory. EEPROM page offset handling assumes valid ethtool page requests for pages 1/2/17 using `offset - 128`. Split interrupts are incompatible with XDP and enforced here.

## Test/Build Signals
Build requires current ethtool ops signatures, DIM/coalesce support, page-pool/XDP-related LIF definitions, and optional PHC compatibility. Runtime validation should cover `ethtool -i`, `-d`, `-S`, link modes for multiple modules, pause/FEC setters, coalescing with and without split interrupts, ring/channel resizing while down and up, RSS key/table changes, RX copybreak bounds, module EEPROM page reads, timestamp info with/without PHC, and `ethtool -r` autoneg reset.
