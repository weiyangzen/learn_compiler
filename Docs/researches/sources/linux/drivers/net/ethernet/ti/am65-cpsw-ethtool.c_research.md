# Research: sources/linux/drivers/net/ethernet/ti/am65-cpsw-ethtool.c

## Purpose

This file implements ethtool operations for the TI K3 AM65 CPSW NUSS slave netdev. It exposes driver identity, message levels, channel counts, ring information, register dumps, hardware statistics, timestamp capabilities, private flags, phylink-backed link/pause/WOL/EEE controls, MAC Merge/IET controls, and interrupt coalescing.

## Important APIs/Data Structures

- `struct am65_cpsw_regdump_hdr` and `struct am65_cpsw_regdump_item` describe module-tagged register dump records returned by ethtool.
- `am65_cpsw_regdump[]` lists register ranges for NUSS, RGMII status, MDIO, CPSW, port 0, port 1, CPTS, ALE, and an ALE table pseudo-record.
- `struct am65_cpsw_stats_regs` mirrors the CPSW hardware stats block, including host/slave counters, ALE drops, priority counters, and IET counters.
- `struct am65_cpsw_ethtool_stat` and `AM65_CPSW_STATS()` map ethtool statistic names to offsets in `struct am65_cpsw_stats_regs`.
- `am65_host_stats[]` and `am65_slave_stats[]` define the exported statistics string and data order.
- `am65_cpsw_ethtool_priv_flags[]` currently exposes `p0-rx-ptype-rrobin`.
- `am65_cpsw_ethtool_ops_slave` is the exported ethtool operations table consumed by the AM65 CPSW netdev setup.

## Control Flow

- Ethtool operations begin with `am65_cpsw_ethtool_op_begin()`, which resumes the device through runtime PM, and end with `am65_cpsw_ethtool_op_complete()`, which drops the runtime PM reference.
- Driver info and message-level callbacks read or update `am65_cpsw_common` and `am65_cpsw_ndev_priv` fields.
- Channel callbacks report `AM65_CPSW_MAX_QUEUES` and current Tx/Rx channel counts; setting channels is rejected while `common->usage_count` indicates an active interface.
- Register dump length calculation accounts for fixed register ranges and the dynamic number of ALE entries. The dump callback writes module ID, length, offset/value pairs, and ALE table contents.
- Statistics callbacks copy host stats from the host port stat base and slave stats from the selected netdev port stat base. MAC stats fill standardized ethtool MAC-stat fields when aggregate stats are requested.
- Link, pause, WOL, EEE, and autoneg reset callbacks delegate to the port's phylink instance.
- Timestamp info reports software/hardware timestamping and PHC index when `CONFIG_TI_K3_AM65_CPTS` is enabled, otherwise it falls back to generic ethtool timestamp info.
- Private flags can toggle port 0 RX packet-type round-robin only when the interface is down and QoS/EST is not in conflict.
- MAC Merge callbacks read and write IET registers under `priv->mm_lock`, enforce QoS feature availability, apply errata/fragment-size rules, update verification state, and commit preemptible traffic classes.
- Coalescing callbacks get and set per-queue Tx/Rx pacing timeouts in microseconds, enforcing a minimum nonzero value of 20 usec.

## Dependencies

- Internal AM65 CPSW headers: `am65-cpsw-nuss.h`, `am65-cpsw-qos.h`, `cpsw_ale.h`, and `am65-cpts.h`.
- Kernel ethtool, phylink, platform device, runtime PM, and timestamp APIs.
- CPSW ALE helpers such as `cpsw_ale_get_num_entries()` and `cpsw_ale_dump()`.
- Optional compile-time behavior from `CONFIG_TI_K3_AM65_CPTS` and `CONFIG_TI_AM65_CPSW_QOS`.
- Hardware register bases and fields supplied by `struct am65_cpsw_common`, `struct am65_cpsw_host`, `struct am65_cpsw_port`, and `struct am65_cpsw_ndev_priv`.

## Integration Points

- Exported as `const struct ethtool_ops am65_cpsw_ethtool_ops_slave`, which the AM65 CPSW core assigns to slave netdevs.
- Integrates with runtime PM so register reads happen while the device is powered.
- Integrates with phylink for link settings, pause parameters, wake-on-LAN, EEE, and nway reset.
- Integrates with CPTS for hardware timestamp reporting and PHC index lookup.
- Integrates with QoS/IET code through `am65_cpsw_iet_common_enable()` and `am65_cpsw_iet_commit_preemptible_tcs()`.
- Integrates with the ALE block for register dumps and ALE table export.

## Risks

- Register dump length and write position must stay in sync. The ALE table pseudo-record uses dynamic length and must not overrun the buffer supplied by ethtool.
- `am65_cpsw_get_regs()` increments `pos` in u32 units while record lengths are byte-oriented; any mismatch in length accounting can make dumps hard to parse.
- Channel and private-flag setters reject changes while the interface is active. Missing that guard in future setters could race with DMA or QoS state.
- MAC Merge state changes touch several registers and saved `original_max_blks`; partial failures or missing lock coverage could leave IET state inconsistent.
- Coalescing setters silently store pacing timeouts in nanoseconds derived from microseconds; callers must preserve unit conversion.
- The private flag conflicts with EST/QoS. Bypassing the conflict check could break QoS scheduling assumptions.

## Test/Build Signals

- Build signal: `CONFIG_TI_K3_AM65_CPSW_NUSS` should link this file into `ti-am65-cpsw-nuss.o`.
- Runtime PM signal: ethtool commands should call begin/complete without leaving unbalanced PM references.
- Ethtool signal: `ethtool -i`, `-S`, `-d`, `-l`, `-c`, `--show-priv-flags`, link settings, pause, WOL, EEE, and timestamp queries should all route through this operations table.
- Optional-feature signal: timestamp info should expose a PHC index only with CPTS enabled; MAC Merge operations should return `-EOPNOTSUPP` unless QoS support is enabled.
- Validation signal: setting channel counts or private flags while the interface is running should return `-EBUSY`; setting nonzero coalescing below 20 usec should return `-EINVAL`.
