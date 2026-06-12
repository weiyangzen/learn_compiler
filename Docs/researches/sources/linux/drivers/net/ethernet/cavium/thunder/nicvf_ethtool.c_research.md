# Research: sources/linux/drivers/net/ethernet/cavium/thunder/nicvf_ethtool.c

## Purpose

This file implements ethtool support for the Thunder NIC virtual-function netdev. It exposes link settings, driver info, message level, hardware/driver/queue/BGX stats, register dumps, ring sizing, RSS configuration, channel counts, pause parameters, and timestamping capabilities.

## Important APIs/Data Structures

- `struct nicvf_stat` maps an ethtool string to a `u64` index inside a stats structure.
- `nicvf_hw_stats[]`, `nicvf_drv_stats[]`, and `nicvf_queue_stats[]` define the exported statistics layout.
- `nicvf_ethtool_ops` registers all ethtool callbacks for the VF.
- RSS callbacks use `struct ethtool_rxfh_param`, `struct ethtool_rxfh_fields`, and `struct nicvf_rss_info`.
- Ring/channel callbacks modify `struct queue_set` sizes and `struct nicvf` queue counts.

## Control Flow

- Stats string/count callbacks compute a layout containing hardware stats, per-CPU driver stats, primary and secondary qset queue stats, and BGX Rx/Tx stats.
- `nicvf_get_ethtool_stats()` refreshes NIC and LMAC stats, aggregates per-CPU driver counters, updates queue stats, and writes values in the same order as strings.
- Register dump reads VF global, mailbox, interrupt, RSS, Tx/Rx stat, CQ, RQ, SQ, and RBDR registers into a `NIC_VF_REG_COUNT`-sized buffer.
- Ring parameter updates clamp to supported power-of-two lengths, reject pass1 silicon, and restart the device if it is running.
- RSS field and table/key setters update local RSS state, write RSS key registers, and ask PF/hardware to reconfigure RSS.
- Channel changes stop the interface if needed, recompute primary/secondary qset usage, adjust XDP feature exposure, set real queue counts, and reopen.
- Pause parameter operations use PF mailbox `NIC_MBOX_MSG_PFC`; timestamp info reports PHC capabilities when a Cavium PTP clock is attached.

## Dependencies

- Uses Linux ethtool, PCI, net timestamping, XDP feature, and netdev APIs.
- Depends on `nic.h`, `nic_reg.h`, `nicvf_queues.h`, `q_struct.h`, `thunder_bgx.h`, and Cavium PTP helpers.
- Relies on VF main/queue functions such as `nicvf_update_stats()`, `nicvf_update_lmac_stats()`, `nicvf_update_rq_stats()`, `nicvf_update_sq_stats()`, `nicvf_open()`, `nicvf_stop()`, `nicvf_config_rss()`, and `nicvf_send_msg_to_pf()`.

## Integration Points

- Called by VF setup through `nicvf_set_ethtool_ops()`.
- PF mailbox is used indirectly for PFC and BGX/LMAC stats updates.
- Queue and RSS changes coordinate with the running netdev by stopping and reopening where needed.
- Secondary qsets are included in user-visible stats and queue strings.

## Risks

- Stats string order, stats count, and value emission must remain exactly aligned or userspace will label counters incorrectly.
- In `nicvf_get_regs()`, the RX statistics loop increments `i` but uses `stat` in the register address expression; this appears to read the wrong RX stat offset and should be audited.
- Ring resizing restarts the netdev without checking `nicvf_open()` failure after `nicvf_stop()`.
- `tmp_stats` is an `int` while driver stats are `u64`, so large per-CPU counter sums can truncate before being written to the `u64` ethtool buffer.
- Channel changes interact with XDP queue accounting and secondary qsets; invalid transitions can leave queue counts inconsistent.

## Test/Build Signals

- Build signal: `CONFIG_THUNDER_NIC_VF` links this file into `nicvf` through the Thunder Makefile.
- Runtime signal: `ethtool -S`, `ethtool -d`, `ethtool -g/-G`, `ethtool -x/-X`, channel changes, pause get/set, and timestamp info should complete on a configured VF.
- Failure signal: register dump bus errors, mismatched stat names/counts, RSS `-EIO` when disabled, pass1 ring-change rejection, or mailbox `-EAGAIN` on pause set identify expected or problematic edges.
