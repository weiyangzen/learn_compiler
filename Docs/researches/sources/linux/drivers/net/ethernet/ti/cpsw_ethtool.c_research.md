# Research: sources/linux/drivers/net/ethernet/ti/cpsw_ethtool.c

## Purpose
`cpsw_ethtool.c` provides shared ethtool support for CPSW drivers. It exports message-level, coalescing, statistics, pause, WOL, register dump, channel count, PHY link settings, EEE, ring parameter, and timestamp capability helpers used by both legacy `cpsw.c` and switchdev `cpsw_new.c`.

## Important APIs/Data Structures
- `struct cpsw_hw_stats` mirrors the hardware statistics register block.
- `struct cpsw_stats` describes statistic names, source type, field size, and offset.
- `cpsw_gstrings_stats[]` lists hardware counters exposed under `ETH_SS_STATS`.
- `cpsw_gstrings_ch_stats[]` lists CPDMA channel stats reused for each RX/TX channel.
- Exported ethtool helpers include `cpsw_get_ethtool_stats`, `cpsw_get_strings`, `cpsw_get_sset_count`, `cpsw_get/set_coalesce`, `cpsw_get/set_ringparam`, `cpsw_set_channels_common`, and PHY pass-through helpers.

## Control Flow
- Stats reporting first reads CPSW hardware stats, then iterates active RX channels and TX channels to append CPDMA channel counters.
- Coalescing computes an interrupt pacer prescale and RX/TX interrupt max values from requested RX coalesce usecs, clamps to hardware limits, and writes wrapper registers.
- `cpsw_ethtool_op_begin/complete` wrap ethtool operations in runtime-PM get/put.
- Channel resizing validates requested counts, suspends the data path, creates/destroys CPDMA channels, updates every running slave netdev's real queue counts, resplits NAPI budgets, recreates XDP RX queues if needed, and resumes traffic.
- Ring resizing only supports RX pending descriptors; it suspends data flow, asks CPDMA to change RX descriptor count, recreates XDP RX queues when running, and resumes or closes devices on failure.
- Timestamp info reports full hardware timestamp capabilities when `CONFIG_TI_CPTS` is enabled and software-only timestamping otherwise.

## Dependencies
- Uses shared CPSW state from `cpsw_priv.h`, ALE dump APIs from `cpsw_ale.h`, CPDMA channel stats/control APIs, CPTS timestamp data, PHY ethtool helpers, runtime PM, and Linux ethtool structures.
- Depends on the global `cpsw_slave_index` callback supplied by the active front-end driver.

## Integration Points
- `cpsw.c` and `cpsw_new.c` register ethtool ops that mostly delegate into this file.
- Channel changes require the front-end driver's RX completion callback as a parameter to `cpsw_set_channels_common`.
- WOL, link ksettings, EEE, and autoneg restart use `cpsw->slaves[slave_no].phy`.
- Register dump length is derived from `cpsw_ale_get_num_entries`, and register content is the ALE table dump.
- Data-path suspend/resume coordinates with NAPI/interrupt helpers and `cpsw_fill_rx_channels` from `cpsw_priv.c`.

## Risks
- `cpsw_slave_index` must be initialized before ethtool helpers run; an incorrect mapping targets the wrong PHY or slave register state.
- Channel and ring resizing affect all netdevs sharing one CPSW/CPDMA instance, not just the netdev receiving the ethtool request.
- Failure during resizing intentionally closes all devices via `cpsw_fail`, so partial failures are disruptive.
- Coalescing only advertises RX usecs but writes both RX and TX pacing registers.
- `cpsw_get_ethtool_stats` reads offsets as `u32`; struct/register layout must match hardware exactly.

## Test/Build Signals
- Validate `ethtool -S`, `-c/-C`, `-l/-L`, `-g/-G`, `-d`, pause, WOL, ksettings, EEE, and timestamp info on both front-end drivers.
- Exercise channel/ring changes while interfaces are up and down, with XDP attached, and with multiple slave netdevs running.
- Build with and without `CONFIG_TI_CPTS` to verify timestamp capability branches.
- Confirm unsupported queue counts on `quirk_irq` devices return `-EOPNOTSUPP`.
