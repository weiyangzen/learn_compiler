# Research: sources/linux/drivers/net/ethernet/marvell/octeon_ep_vf/octep_vf_ethtool.c

## Purpose
This file implements ethtool support for the Octeon EP VF driver. It reports driver identity, link state/settings, channel counts, and global/per-queue statistics, including firmware-provided interface stats fetched through the PF/VF mailbox.

## Important APIs/Data Structures
The public API is `octep_vf_set_ethtool_ops()`. Local callbacks include `octep_vf_get_drvinfo()`, `octep_vf_get_strings()`, `octep_vf_get_sset_count()`, `octep_vf_get_ethtool_stats()`, `octep_vf_get_link_ksettings()`, and `octep_vf_get_channels()`. String arrays define global, TX queue, and RX queue statistic names. The link-mode macro maps Octeon link mode bits to ethtool link mode bitmaps.

## Control Flow
When ethtool asks for stats, the driver first fetches interface stats from PF via `octep_vf_get_if_stats()`, then appends global counters and queue counters to the output array. Link settings fetch fresh link info via mailbox, populate supported/advertising modes, autoneg, port, speed, and duplex. Channel reporting reads active and max IO ring config.

## Dependencies
The file depends on Linux ethtool, PCI, netdevice APIs, `octep_vf_config.h`, and `octep_vf_main.h`. It indirectly depends on VF mailbox bulk reads for current hardware stats and link information.

## Integration Points
`octep_vf_probe()` installs these ops on the netdev. `octep_vf_get_if_stats()` and `octep_vf_get_link_info()` are implemented in `octep_vf_main.c` and use `octep_vf_mbox.c`. Queue stats come from VF TX/RX queue processing.

## Risks
`octep_vf_get_sset_count()` sizes stats using active queues, while `octep_vf_get_ethtool_stats()` loops over `OCTEP_VF_MAX_QUEUES` for TX stats; that can overrun the ethtool data buffer if active queues are less than max. Mailbox failures are ignored in stats/link callbacks, so stale values can be reported. Link mode mapping uses a `u32` local for fields stored as `u64`, potentially truncating modes above bit 31 if added later.

## Test/Build Signals
Build signals include successful ethtool ops table compilation. Runtime checks include `ethtool -i`, `ethtool -S`, `ethtool -k`, `ethtool <iface>`, and `ethtool -l` returning coherent values without buffer warnings or mailbox errors.
