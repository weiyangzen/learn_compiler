# Research: sources/linux/drivers/net/ethernet/brocade/bna/bnad_ethtool.c

## Purpose
`bnad_ethtool.c` provides the BNA netdev driver's ethtool surface: link settings, driver info, coalescing, ring sizes, pause settings, statistics strings/data, EEPROM access, and firmware flashing.

## Important APIs/Data Structures
- Main registration is `bnad_set_ethtool_ops`, which assigns `bnad_ethtool_ops` to the netdev.
- Link/info APIs: `bnad_get_link_ksettings`, `bnad_set_link_ksettings`, `bnad_get_drvinfo`, and `bnad_get_wol`.
- Coalescing/ring/pause APIs: `bnad_get_coalesce`, `bnad_set_coalesce`, `bnad_get_ringparam`, `bnad_set_ringparam`, `bnad_get_pauseparam`, and `bnad_set_pauseparam`.
- Stats APIs: `bnad_get_strings`, `bnad_get_ethtool_stats`, `bnad_get_sset_count`, `bnad_get_stats_count_locked`, and `bnad_per_q_stats_fill`.
- EEPROM/flash APIs: `bnad_get_eeprom_len`, `bnad_get_eeprom`, `bnad_set_eeprom`, `bnad_flash_device`, and `bnad_get_flash_partition_by_offset`.
- Static string tables and counter constants define the exported `ethtool -S` layout.

## Control Flow
- Link settings advertise fixed 10G full-duplex fibre modes, no autonegotiation, and report speed/duplex based on carrier state.
- Coalescing validates nonzero usec values within firmware timer limits, toggles adaptive RX coalescing/DIM, updates TX/RX coalescing timeouts, and pushes changes to active BNA TX/RX objects under locks.
- Ring parameter changes validate power-of-two queue depths within bounds. If the device is running, RX and/or TX objects are destroyed and recreated, and RX VLAN/broadcast/MAC/filter state is restored.
- Stats string generation emits global net stats, software driver stats, hardware MAC/BPC/RAD/RLB/FC stats, active TXF/RXF stats, CQ stats, RXQ stats, and TXQ stats. Data collection mirrors that ordering under `conf_mutex` and `bna_lock`.
- EEPROM read/write first maps the requested offset to a flash partition using flash attributes, then calls BFA flash read/update with a completion.
- Firmware flashing loads a user-named firmware blob via `request_firmware` and writes it to the firmware image partition.

## Dependencies
- Includes `cna.h`, Linux netdev/skbuff/ethtool/rtnetlink headers, `bna.h`, and `bnad.h`.
- Uses BNA helpers for queue masks, attribute limits, ENET pause config, RX/TX coalescing setters, RX/TX destroy/setup, VLAN restore, broadcast enable, MAC set, and stats fill.
- Uses BFA IOC/flash APIs and `bnad_cb_completion` for async flash operations.

## Integration Points
- `bnad_netdev_init` in `bnad.c` calls `bnad_set_ethtool_ops`.
- Ring/coalescing changes call exported setup/teardown functions in `bnad.c` and BNA lifecycle APIs behind them.
- Stats are synchronized with `bnad_netdev_qstats_fill` and `bnad_netdev_hwstats_fill` from `bnad.c`.
- Firmware file names for normal module firmware are declared in `cna.h`, but `flash_device` accepts the ethtool-provided firmware name.

## Risks
- Stats string and data order must stay exactly aligned. Any change to `bnad_net_stats_strings`, hardware stat layout, active rid iteration, or per-queue count logic can corrupt `ethtool -S` output.
- The RXF string loop shifts `bmap` both in the `for` iteration and inside the body, which is a suspicious pattern and should be reviewed if stats counts appear wrong.
- `bnad_set_coalesce` clears `BNAD_CF_DIM_ENABLED` and then checks the same bit before stopping the DIM timer, making the timer-stop condition look unreachable in that branch.
- Ring changes rebuild live queues; failures can leave some queues recreated and others absent, with only partial error aggregation.
- EEPROM/flash operations are high impact and depend on partition lookup, magic validation, firmware command completion, and firmware blob lifetime.

## Test/Build Signals
- Build signals include compatibility with current `struct ethtool_ops` signatures and coalesce/ringparam helper types.
- Runtime tests should cover `ethtool -i`, `ethtool -k`, `ethtool -c/-C`, `ethtool -g/-G`, `ethtool -a/-A`, `ethtool -S`, EEPROM read/write with valid magic, and firmware flash failure handling.
- Regression checks should compare `get_sset_count`, stats strings, and stats data lengths under closed, open, MSI-X, INTx, single-RX, and multi-RX-path configurations.
