# Research: sources/linux/drivers/net/dsa/mxl862xx/mxl862xx.c

## Purpose

This file is the main DSA driver for the MaxLinear MxL862xx switch family. It binds an MDIO-discovered switch device to DSA, resets and waits for firmware readiness, configures firmware bridges and bridge ports, relays PHY MDIO accesses through firmware, manages VLAN Filter and Extended VLAN hardware blocks, implements FDB/MDB/STP/bridge-flag callbacks, and exposes hardware statistics through DSA and ethtool callbacks.

The driver talks to firmware through `mxl862xx_api_wrap()` using the local `MXL862XX_API_READ`, `MXL862XX_API_WRITE`, and `MXL862XX_API_READ_QUIET` wrappers. Most behavior is expressed as command-structure population followed by firmware API calls.

## Important APIs/Data Structures

- `mxl862xx_switch_ops`: DSA callback table. It wires setup/port setup, bridge, VLAN, FDB/MDB, STP, flood control, statistics, and phylink capability callbacks into DSA.
- `mxl862xx_phylink_mac_ops`: stub MAC operations; link configuration is effectively delegated elsewhere while `phylink_get_caps` advertises internal 10/100/1000/2500 support.
- `mxl862xx_mib[]` and `mxl862xx_rmon_ranges[]`: ethtool statistics metadata, including hardware-specific counters and RMON histogram ranges.
- `mxl862xx_evlan_rule_desc`: compact description of Extended VLAN filters and treatments used to program ingress and egress VLAN transformations.
- `ingress_aware_final[]`, `vid_accept_standard[]`, `vid_accept_egress_unaware[]`: rule templates for VLAN-aware ingress catchalls and egress tag stripping.
- `mxl862xx_vf_block`, `mxl862xx_evlan_block`, `mxl862xx_vf_vid`, `mxl862xx_port`, and `mxl862xx_priv`: defined in the companion header and used here as the primary software model for firmware resources.
- `mxl862xx_port_stats`: 64-bit accumulated software counters backed by periodically sampled firmware RMON counters.

## Control Flow

Probe allocates `mxl862xx_priv` and `dsa_switch`, initializes host-side access through `mxl862xx_host_init()`, initializes per-port work and stats locks, then registers the switch with DSA. During DSA setup, `mxl862xx_setup()` resets the switch, waits for firmware by reading firmware version and common config, computes per-user-port EVLAN and VLAN Filter budgets, creates a shared zero-rate drop meter for flood blocking, starts delayed stats polling, and registers the child MDIO bus from the `mdio` device-tree child.

Per-port setup first disables DMA, flushes the MAC table for the port, rejects DSA cascade ports, configures SP tagging and CTP assignment, and then diverges for CPU and user ports. CPU ports are assigned to the default bridge and left EVLAN-transparent. User ports get a permanent single-port firmware bridge/FID, standalone flood policy, bridge-port configuration, allocated ingress and egress EVLAN blocks, and a per-port VLAN Filter block with a VID-0 discard sentinel.

Bridge join allocates a firmware bridge for a DSA bridge number on first use, then synchronizes each bridge member with `mxl862xx_set_bridge_port()`. Leave resynchronizes remaining members, returns the leaving port to its single-port bridge, disables its EVLAN use, clears PVID, and frees the firmware bridge when the DSA bridge has no members.

VLAN operations maintain software PVID, VLAN Filter membership, and egress EVLAN rules. VLAN-aware ingress uses a fixed set of final rules; egress EVLAN is generated only for untagged VIDs and its active scan window is narrowed to written entries. Add/delete paths include best-effort rollback so a retry can converge after a firmware write failure.

FDB and MDB callbacks translate DSA databases into firmware FIDs. FDB operations add/remove/query MAC table entries, while MDB operations preserve or shrink firmware portmaps for multicast addresses.

Statistics are sampled by `mxl862xx_stats_work_fn()`, which polls available ports every two seconds. `mxl862xx_stats_poll()` reads RMON counters, computes 32-bit deltas for packet/error/drop counters, handles byte counters as 64-bit deltas, and stores accumulated results under a per-port spinlock. `get_stats64` returns the accumulated snapshot and schedules an immediate refresh for the next read.

## Dependencies

This file depends on Linux DSA, phylink, MDIO, device tree MDIO registration, bridge flags, ethtool stats structures, workqueues, and firmware command definitions from `mxl862xx-api.h`, `mxl862xx-cmd.h`, and `mxl862xx-host.h`. The only local header in the requested set is `mxl862xx.h`, which provides private state and inline firmware portmap helpers.

Important external integration calls include `dsa_register_switch()`, `devm_of_mdiobus_register()`, `dsa_switch_for_each_user_port()`, `dsa_switch_for_each_bridge_member()`, `mxl862xx_reset()`, `mxl862xx_host_init()`, `mxl862xx_host_shutdown()`, and `mxl862xx_api_wrap()`.

## Integration Points

- MDIO driver binding through `mdio_module_driver(mxl862xx_driver)` and OF compatibles `maxlinear,mxl86282` and `maxlinear,mxl86252`.
- DSA switch registration through `dsa_register_switch()` and `mxl862xx_switch_ops`.
- Firmware command API through `MXL862XX_*` command structures and command IDs.
- Bridge integration through DSA bridge numbers mapped to firmware bridge IDs in `priv->bridges`.
- VLAN integration through DSA VLAN callbacks mapped to per-port firmware VLAN Filter and Extended VLAN blocks.
- Host flood integration through deferred `host_flood_work`, because DSA calls `port_set_host_flood` from atomic context.
- Statistics integration through DSA `get_stats64` plus ethtool MAC/control/pause/RMON/custom stats callbacks.

## Risks

- EVLAN rule ordering is critical. The comments document that broad `NO_FILTER` rules would corrupt standard 802.1Q VID-tagged frames if placed before the accept guards.
- Firmware resource budgets are divided equally among user ports. A port can return `-ENOSPC` when its per-port VF or EVLAN block fills, even if global capacity might exist elsewhere.
- EVLAN/VF rollback is best effort and does not undo every firmware write atomically. Failed VLAN operations rely on retry convergence.
- The permanent single-port FID allocated during `mxl862xx_port_setup()` is intentionally leaked if setup fails after allocation.
- `mxl862xx_stats_poll()` assumes the two-second poll interval is enough to avoid more than one 32-bit wrap between samples.
- Host flood work depends on `setup_done` plus RTNL serialization to avoid acting after teardown.
- A CRC-error path is hinted by flags but not implemented in this file; behavior depends on host-layer code outside the requested set.

## Test/Build Signals

- Build coverage requires this file to compile as the MDIO DSA driver with the companion MxL862xx headers and host/API command files.
- Runtime probe signals include reset success, firmware version logging from `mxl862xx_wait_ready()`, successful drop-meter setup, child MDIO registration, and successful `dsa_register_switch()`.
- VLAN tests should cover VLAN-aware ingress, VLAN-unaware egress stripping, PVID changes, untagged VID removal, VF block exhaustion, and rollback after injected firmware failures.
- Bridge tests should cover standalone forwarding, bridge join/leave, flood and learning flags, STP transitions, FDB/MDB add/delete/dump, and CPU-port transparency.
- Statistics tests should check periodic accumulation, forced refresh through `get_stats64`, 32-bit counter wrap, and ethtool custom/RMON/MAC/pause mappings.
