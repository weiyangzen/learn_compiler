# Research: sources/linux/drivers/net/ethernet/google/gve/gve_ethtool.c

## Purpose

This file implements the driver's `ethtool_ops`. It exposes driver identity, statistics, private flags, queue/channel configuration, ring parameters, RX flow classification, RSS configuration, interrupt coalescing, reset, tunables, link settings, and timestamp capability information to userspace.

## Important APIs and Data Structures

- `gve_ethtool_ops`: exported operation table attached to `net_device` in `gve_main.c`.
- Statistic name arrays: main driver stats, per-RX stats, per-TX stats, admin queue stats, and private flags.
- `gve_get_ethtool_stats`: collects software ring counters, NIC-reported stats, XDP counters, and admin queue counters into the ethtool data vector.
- Channel operations: `gve_get_channels`, `gve_set_channels`.
- Ring operations: `gve_get_ringparam`, `gve_set_ringparam`, and helpers for validating descriptor counts.
- Tunables/private flags: RX copybreak and `report-stats`.
- Flow/RSS operations: `gve_set_rxnfc`, `gve_get_rxnfc`, `gve_get_rxfh`, `gve_set_rxfh`, key/indir size helpers.
- Coalescing: `gve_get_coalesce`, `gve_set_coalesce`, limited to DQO.
- Timestamp info: `gve_get_ts_info`.

## Control Flow

Userspace ethtool calls enter through `gve_ethtool_ops`. String/count calls build a stat schema whose order must match `gve_get_ethtool_stats`. Stats collection first aggregates main RX/TX counters under `u64_stats` protection, then maps NIC stats-report rows by queue ID, emits per-ring software counters, conditionally includes NIC counters, appends XDP counters, and finally appends admin queue counters.

Configuration operations validate requests before calling core reconfiguration helpers in `gve_main.c`. Channel changes enforce nonzero RX/TX counts and stricter queue symmetry when XDP is installed. Ring changes compose a current allocation config, update RX buffer length, header-split, and descriptor sizes, then either call `gve_adjust_config` on a running device or update stored values for the next open. Coalescing changes are rejected for GQI and otherwise update all active DQO notification blocks.

Flow classification dispatches add/delete/query commands to `gve_flow_rule.c` and admin queue queries. RSS operations either serve/update a local cache or query/configure through the admin queue. Timestamp info advertises RX hardware timestamping only when the clock is enabled.

## Dependencies

The file includes `gve.h`, `gve_adminq.h`, `gve_dqo.h`, `gve_utils.h`, and `<linux/rtnetlink.h>`. It depends on `rtnl` serialization for stats, Linux ethtool structures, admin queue commands for stats/link/RSS/flow rules, DQO ITR helpers, and queue state helpers from the main driver.

## Integration Points

`gve_main.c` installs `gve_ethtool_ops` during probe and provides `gve_adjust_queues`, `gve_adjust_config`, `gve_reset`, RSS initialization, header-split support checks, RX buffer-size validation, and flow-rule reset. `gve_flow_rule.c` handles ntuple rule translation. DQO RX timestamp support in `gve_ptp.c` and `gve_rx_dqo.c` is surfaced through `get_ts_info`.

## Risks

The stat-name arrays and data-fill order must stay exactly synchronized. NIC stats index calculation changes when queues are stopped, so queue-ID mapping errors can shift values under the wrong names. `gve_set_channels` must preserve XDP queue invariants or XDP TX queues may no longer map one-to-one with RX queues. Ring and header-split changes may require full queue teardown on a live device. The private `report-stats` flag starts/stops timers and zeroes stats memory, so races with stats report work must remain controlled by existing locks/timer APIs.

## Test and Build Signals

Build signals include successful initialization of `struct ethtool_ops` fields and compatibility with current ethtool APIs. Runtime tests should cover `ethtool -S`, channel changes, ring-size changes, RX buffer length/header-split changes, `--set-priv-flags report-stats`, DQO coalescing, RSS get/set, ntuple add/delete/list, reset through ethtool, link settings query, and timestamp capability reporting with and without PTP clock support.
