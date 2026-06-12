# Research: sources/linux/drivers/net/dsa/bcm_sf2.c

## Purpose
`bcm_sf2.c` is the platform and DSA integration driver for Broadcom Starfighter 2 Ethernet switch cores. It binds device-tree compatible SF2 variants, maps the hardware register windows, creates a B53-backed DSA switch, manages switch reset/clock/interrupt state, and implements SF2-specific port, phylink, WoL, MDIO, and statistics behavior around common B53 switch services.

## Important APIs and data structures
- `bcm_sf2_sw_probe()`, `bcm_sf2_sw_remove()`, and `bcm_sf2_sw_shutdown()` are the platform driver lifecycle entry points.
- `bcm_sf2_ops` is the DSA switch operations table. Many bridge, VLAN, FDB, MDB, mirroring, EEE, and ageing operations are delegated to B53 helpers, while SF2-specific hooks cover setup, suspend/resume, phylink, WoL, port enable/disable, and RXNFC.
- `bcm_sf2_phylink_mac_ops` provides `mac_config`, `mac_link_down`, and `mac_link_up`.
- `bcm_sf2_io_ops` adapts B53 page/register accesses to the SF2 `core` register window.
- `struct bcm_sf2_of_data` maps compatible strings to device type, register offset tables, core alignment, CFP rule count, and crossbar dimensions.
- Private state is `struct bcm_sf2_priv` from `bcm_sf2.h`, reached through `bcm_sf2_to_priv()`.

## Control flow
Probe allocates `bcm_sf2_priv`, a B53 device, and platform data, then reads the OF match data to initialize device type, register offsets, CFP capacity, and crossbar metadata. It obtains reset and clock resources, maps the six register windows named by `BCM_SF2_REGS_NAME`, resets the switch, configures the BCM4908 crossbar when applicable, briefly powers the internal GPHY for MDIO registration, resets the CFP block, disables/request interrupts, resets MIB counters, reads hardware revision fields, and finally calls `b53_switch_register()`.

DSA setup enables valid user ports with `bcm_sf2_port_setup()`, enables CPU/IMP ports with `bcm_sf2_imp_setup()`, disables unused ports, configures VLANs through B53, enables ACB flow-control behavior, and registers B53 devlink resources. Port enable/disable updates memory power, Broadcom tag handling, QoS queue mapping, MoCA interrupts, GPHY power, ACB thresholds, and the dynamic switch clock divider.

Phylink callbacks program RGMII/MII/REVMII mode registers, link override registers, speed/duplex/pause bits, and EEE state. Suspend disables interrupts and ports and may gate clocks; resume reenables clocks, resets hardware, restores crossbar/CFP/GPHY state, and reruns DSA setup. WoL programming tracks a per-port mask and forwards supported options to the conduit netdev.

## Dependencies
This file depends on the Linux platform, OF, reset, clock, IRQ, PHY/phylink, MDIO, ethtool, bridge, and DSA APIs. It also depends heavily on B53 infrastructure via `b53/b53_priv.h`, `b53/b53_regs.h`, and common B53 helper functions. Local dependencies are `bcm_sf2.h`, `bcm_sf2_regs.h`, and CFP functions implemented in `bcm_sf2_cfp.c`.

## Integration points
- Device-tree compatibles: `brcm,bcm4908-switch`, `brcm,bcm7445-switch-v4.0`, `brcm,bcm7278-switch-v4.0`, and `brcm,bcm7278-switch-v4.8`.
- The DSA core consumes `bcm_sf2_ops` and `bcm_sf2_phylink_mac_ops`.
- The B53 core consumes `bcm_sf2_io_ops` and provides most switch-table operations.
- The MDIO path wraps a master `brcm,unimac-mdio` bus with an SF2 user bus and intercepts Broadcom pseudo-PHY accesses on selected hardware.
- CFP RX classification support is surfaced through ethtool `get_rxnfc` and `set_rxnfc`.

## Risks
- The visible code contains a duplicated `case BCM4908_DEVICE_ID:` in `bcm_sf2_crossbar_setup()`, which is a compile-time duplicate case error in C.
- `bcm_sf2_gphy_enable_set()` has an extra closing brace before the final `reg_writel()`, which would break compilation in this snapshot.
- `bcm_sf2_ops` assigns `.port_mdb_del` twice, another duplicate designated initializer risk.
- MDIO registration mutates OF properties and unregisters pre-existing PHY devices for pseudo-PHY workaround handling; this is delicate and version/platform specific.
- Resume calls `ds->ops->setup(ds)` after reset, so setup must remain idempotent with respect to B53, CFP, ports, clocks, and interrupts.
- MoCA link state relies on interrupt bank layout and `port_sts[7]`, so wrong port identification can desynchronize phylink.

## Test/build signals
Build coverage should include at least the SF2 driver objects with B53, DSA, phylink, OF, reset, and clock support enabled. Compile testing this snapshot should flag the malformed brace, duplicate case, and duplicate DSA ops initializer before runtime testing. Runtime signals include successful platform probe, `Starfighter 2 top/core` dev_info output, DSA switch registration, working user MDIO reads, link-up/down phylink callbacks, ethtool stats including CFP counters, WoL option propagation, suspend/resume without lost CFP rules, and MoCA link interrupt handling.
