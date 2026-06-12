# Research: sources/linux/drivers/net/ethernet/fungible/funeth/funeth_ethtool.c

## Purpose
`funeth_ethtool.c` implements the ethtool surface for Fungible Ethernet netdevices. It translates between ethtool requests and Fungible admin-port commands, exposes link, pause, FEC, module EEPROM, coalescing, queue, RSS, timestamp, register, and statistics controls, and installs the resulting `struct ethtool_ops` on each netdev.

## Important APIs/Data Structures
- `fun_set_ethtool_ops()` assigns the static `fun_ethtool_ops` table to `netdev->ethtool_ops`.
- Link APIs include `fun_get_link_ksettings()`, `fun_set_link_ksettings()`, `fun_restart_an()`, `fun_change_advert()`, `fun_link_modes_to_ethtool()`, and `fun_advert_modes()`.
- Pause and FEC APIs include `fun_get_pauseparam()`, `fun_set_pauseparam()`, `fun_get_fecparam()`, `fun_set_fecparam()`, and `to_ethtool_fec()`.
- Queue and interrupt moderation APIs include `fun_get_channels()`, `fun_set_channels()`, `fun_get_ringparam()`, `fun_set_ringparam()`, `fun_get_coalesce()`, and `fun_set_coalesce()`.
- RSS APIs include `fun_get_rxfh_indir_size()`, `fun_get_rxfh_key_size()`, `fun_get_rxfh()`, and `fun_set_rxfh()`.
- Statistics are described by static name arrays for MAC, Tx, XDP Tx, Rx, and TLS counters, then exposed through `fun_get_sset_count()`, `fun_get_strings()`, `fun_get_ethtool_stats()`, and newer ethtool statistic callbacks.
- Hardware register dump uses NVMe register offsets read from `fp->fdev->bar`.

## Control Flow
Most handlers validate ethtool input, convert it to Fungible capability bits or queue parameters, and either update cached driver state or send synchronous admin commands through helpers such as `fun_port_write_cmd()`, `fun_port_read_cmd()`, `fun_config_rss()`, `fun_change_num_queues()`, and `fun_replace_queues()`. Link reads take a seqcount-protected snapshot because link state is updated asynchronously. Coalescing writes update cached defaults and live queue doorbell values when queues exist. Ring-depth changes replace queues when the interface is running; channel-count changes use incremental queue resize when up and only adjust real queue counts when down. RSS changes are applied immediately if the netdev is running and cached for the next open if it is down.

## Dependencies
- Kernel ethtool, netdevice, PCI, NVMe register, rtnetlink, and linkmode APIs.
- Fungible driver-private state from `funeth.h`, port constants from `fun_port.h`, and queue/stat structures from `funeth_txrx.h`.
- Admin command helpers and queue-management functions implemented in `funeth_main.c`.
- Per-queue counters guarded by `u64_stats_sync` through `FUN_QSTAT_READ()`.

## Integration Points
- Installed from `fun_create_netdev()` after netdev features and queue defaults are configured.
- Link, pause, FEC, LED, MAC statistics, and module EEPROM paths integrate with Fungible port admin keys and capabilities.
- Channel and ring ethtool operations call the netdev queue replacement/resizing paths in `funeth_main.c`.
- RSS ethtool operations share `fp->rss_cfg`, `fp->rss_key`, and `fp->indir_table` with the data-path bring-up path.
- TLS statistics read atomic counters updated by the kTLS offload file and Tx path.

## Risks
- Link-mode translation must stay synchronized with `FUN_PORT_CAP_*` definitions; missing mappings cause incomplete ethtool reporting or invalid advertising validation.
- Statistics string counts and data emission order must remain identical, or userspace will read mislabeled counters.
- `fun_set_coalesce()` writes live per-queue fields under RTNL assumptions; races would be risky if called outside the expected locking model.
- Queue depth must remain a power of two and respect Rx CQ sizing; bad validation can break ring masks.
- `fun_free_stats_area()` elsewhere must free the same byte size allocated for all MAC/FEC statistics, or stats support can hide memory-management bugs.
- Module EEPROM reads trust the requested length after admin completion; admin response size and request validation need to be correct in the lower layer.

## Test/Build Signals
- Build should confirm the ethtool callback signatures match the target kernel.
- `ethtool`, `ethtool -k`, `ethtool -c`, `ethtool -g`, `ethtool -l`, `ethtool -x`, `ethtool --show-fec`, and stats commands exercise the main operations.
- Runtime queue-resize tests should cover both down and running interfaces.
- Link autonegotiation, forced speed, pause, and FEC tests should verify admin command success and cached state consistency.
- Stats tests should compare `get_sset_count`, string count, and values returned by `get_ethtool_stats`.
