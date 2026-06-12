# Research: sources/linux/drivers/net/dsa/xrs700x/xrs700x.c

## Purpose

This file is the common DSA core for Arrow SpeedChips XRS7003/XRS7004 switches. It detects chip variants, registers the DSA switch, configures ports and forwarding masks, exposes statistics, handles phylink speed programming, implements bridge isolation, and offloads HSR/PRP behavior using hardware policy filters.

## Important APIs/Data Structures

- Exported chip info objects `xrs7003e_info`, `xrs7003f_info`, `xrs7004e_info`, and `xrs7004f_info` provide expected device IDs, names, and port counts.
- `struct xrs700x_mib` and `xrs700x_mibs[]` map hardware MIB registers to ethtool stat names and selected `rtnl_link_stats64` fields.
- DSA callbacks are collected in `xrs700x_ops`, including tag protocol, setup/teardown, STP, phylink caps, ethtool stats, stats64, bridge join/leave, and HSR join/leave.
- Phylink callbacks in `xrs700x_phylink_mac_ops` set selected link speed on link-up.
- Public lifecycle helpers are `xrs700x_switch_alloc()`, `xrs700x_switch_register()`, `xrs700x_switch_remove()`, and `xrs700x_switch_shutdown()`.
- Per-port counters live in `struct xrs700x_port`, protected by `mib_mutex` and published with `u64_stats_sync`.

## Control Flow

- A transport driver calls `xrs700x_switch_alloc()` to allocate the DSA switch and private state, then initializes `priv->regmap` and calls `xrs700x_switch_register()`.
- Register validates the hardware ID against OF match data, sets `ds->num_ports`, allocates regmap fields for port state bits, allocates per-port MIB storage, and calls `dsa_register_switch()`.
- DSA setup resets the switch, initializes each port in disabled/STP state, disables forwarding to non-CPU ports by default, sets CPU/user management mode, installs BPDU policy filters for user ports, and starts delayed MIB polling.
- The MIB worker periodically captures hardware counters, accumulates 32-bit register values into 64-bit software counters, and updates stats64 snapshots.
- Bridge join/leave recomputes forwarding masks so ports only forward within their bridge and to the CPU as appropriate.
- HSR/PRP join waits for both slave ports, validates supported version and port roles, disables both ports, configures HSR registers and forwarding masks, installs supervision-frame policy filters, and toggles netdev HSR feature bits.

## Dependencies

- Uses DSA, phylink, bridge, HSR/PRP, regmap, regmap fields, ethtool, stats64 synchronization, and Ethernet helpers.
- Depends on transport-provided `priv->regmap` and OF match data from I2C/MDIO frontends.
- Depends on register definitions in `xrs700x_reg.h` and shared state declarations in `xrs700x.h`.
- Requires `NET_DSA_TAG_XRS700X` because `xrs700x_get_tag_protocol()` returns `DSA_TAG_PROTO_XRS700X`.

## Integration Points

- I2C and MDIO frontends allocate/register/remove/shutdown the common switch through exported helpers.
- DSA core drives setup, port state, bridge, HSR, stats, and phylink callbacks.
- Hardware MIB counters feed both ethtool private stats and `ndo_get_stats64`-style link stats.
- HSR/PRP integration updates user netdev feature bits for hardware tag insertion/removal, forwarding, and duplicate handling.

## Risks

- MIB accumulation reads low/high 16-bit registers after a capture command; counter width or capture-order mistakes would skew stats.
- Bridge forwarding masks use inverse semantics in hardware (`1 = disable forwarding to port`), making mask construction easy to get wrong.
- HSR/PRP offload only supports ports 1 and 2 and specific protocol versions; partial joins intentionally do nothing until both ports are present.
- Policy filters for BPDU and HSR supervision frames are configured in fixed slots, so future filter use must avoid collisions.
- Port capability assumptions are hard-coded: port 0 RMII 10/100 and ports 1-3 RGMII up to gigabit.

## Test/Build Signals

- Build signal: this common object must export symbols consumed by transport modules.
- Probe signal: `xrs700x_detect()` should read `XRS_DEV_ID0`, match OF data, and set the correct port count.
- Runtime signal: setup should reset the switch, configure ports, and start the delayed MIB worker; teardown should cancel it.
- Stats signal: ethtool stat names/counts must match `xrs700x_mibs[]`, and stats64 reads should be stable under `u64_stats_sync`.
- Bridge/HSR signal: bridge join/leave and HSR/PRP join/leave should visibly change forwarding masks, policy filters, and advertised netdev features.

