# Research: sources/linux/drivers/net/dsa/microchip/ksz_common.c

## Purpose
`ksz_common.c` is the central DSA integration layer for Microchip KSZ, LAN937x, and LAN9646 switch families. It binds chip-specific operation tables to DSA switch operations, detects and validates the switch model, initializes reset/strap/device-tree state, configures common switch behavior, and exposes bridge, VLAN, FDB/MDB, MIB, phylink, PTP, WoL, HSR, tc, DCB, and suspend/resume hooks.

## Important APIs/Data Structures
- `ksz_switch_chips[]` is the exported chip capability table. Each entry records chip id, port count, CPU port mask, queue/IPM counts, register tables, masks/shifts, phylink ops, MIB layout, PTP capability, MDIO behavior, and the selected `ksz_dev_ops`.
- `ksz_dev_ops` instances such as `ksz8463_dev_ops`, `ksz88xx_dev_ops`, `ksz87xx_dev_ops`, `ksz9477_dev_ops`, and `lan937x_dev_ops` route common DSA requests to family-specific implementations in `ksz8.h`, `ksz9477.h`, and `lan937x.h`.
- `ksz_switch_ops` is the DSA-facing method table. It exports tag protocol selection, setup/teardown, PHY access, phylink caps, port setup, bridge/STP, VLAN, FDB/MDB, mirror, statistics, MTU, WoL, timestamping, classifier, tc, EEE, and DCB callbacks.
- `ksz_switch_alloc()`, `ksz_switch_register()`, `ksz_switch_remove()`, `ksz_switch_shutdown()`, `ksz_switch_suspend()`, and `ksz_switch_resume()` are the bus-driver-facing lifecycle API.
- Common helpers cover MIB reads (`ksz_r_mib_stats64()`, `ksz88xx_r_mib_stats64()`, `ksz_init_mib_timer()`), phylink programming, tag protocol binding, STP state updates, wake-reason handling, switch MAC reference management, and drive-strength parsing.

## Control Flow
Bus drivers allocate a `ksz_device` with `ksz_switch_alloc()` and then call `ksz_switch_register()`. Registration handles optional reset GPIO and KSZ8463 strap pinctrl sequencing, initializes mutexes, detects the chip with `ksz_switch_detect()`, validates the detected chip against platform or OF match data, runs chip init, allocates per-port state/counters, parses per-port PHY modes and RGMII delays, and finally calls `dsa_register_switch()`.

When DSA calls `ksz_setup()`, the driver allocates the VLAN cache, resets the switch, parses drive strength, creates PCS state for SGMII-capable variants, sets storm-control defaults, configures the CPU port and reserved STP address handling, initializes MIB state, runs family setup, installs IRQ domains for global/port/PTP interrupts when available, registers the PTP clock for PTP-capable chips, registers MDIO access, initializes DCB global state, and starts the switch.

Per-port setup calls the family `port_setup`, programs default priority-to-queue mapping on non-KSZ8 chips, and initializes DCB defaults. Runtime DSA callbacks mostly validate common policy and then dispatch through `dev_ops`, while common state is maintained for learning/isolation, MIB polling, EEE, tc qdisc offloads, WoL, HSR, and global switch MAC address reference counting.

## Dependencies
- Linux DSA, phylink, switchdev, ethtool, tc, HSR, IRQ domain, MDIO/PHY, GPIO, pinctrl, device tree, regmap, and PM infrastructure.
- Local headers: `ksz_common.h`, `ksz_dcb.h`, `ksz_ptp.h`, `ksz8.h`, `ksz9477.h`, and `lan937x.h`.
- Chip-family implementations supply the actual register programming through `ksz_dev_ops`; this file assumes those operations match each chip entry's register/mask tables.

## Integration Points
- SPI/I2C/other bus frontends use the exported allocation/register/remove/shutdown/suspend/resume functions.
- DSA uses `ksz_switch_ops`; taggers use `ksz_connect_tag_protocol()` to install `ksz_port_deferred_xmit` for timestamp-aware KSZ9893/KSZ9477/LAN937x tagging.
- PTP integration is conditional through `ksz_get_ts_info`, `ksz_hwtstamp_get/set`, `ksz_port_txtstamp`, and `ksz_port_rxtstamp`.
- DCB apptrust/DSCP/default priority callbacks are wired directly into DSA from `ksz_dcb.c`.
- LAN937x-specific hooks are declared in `lan937x.h` and assigned in `lan937x_dev_ops`.

## Risks
- The setup unwind path crosses global IRQ, port IRQ, PTP IRQ, PTP clock, MDIO, and DCB init. Any change to ordering can leak IRQ mappings or leave hardware partially enabled.
- `ksz_switch_detect()` and `ksz_check_device_id()` must remain consistent with `ksz_switch_chips[]` and OF/SPI match tables; a mismatch rejects otherwise functional hardware.
- DCB and tc code relies on `num_ipms` and `num_tx_queues`; incorrect chip metadata can cause invalid queue/IPM mapping.
- Phylink, EEE, SGMII PCS, and RGMII delay handling depend on accurate per-port capability arrays.
- MIB polling runs asynchronously and touches per-port counters under locks; teardown/suspend ordering matters.

## Test/Build Signals
- Build coverage needs the Microchip DSA driver enabled with the bus frontend and optional PTP support to catch conditional symbol wiring.
- Probe-time signals include `found switch: ...` logs, successful `dsa_register_switch()`, MDIO registration, and absence of chip-id mismatch errors.
- Runtime validation should cover bridge/STP transitions, VLAN/FDB/MDB/mirror operations, ethtool stats, phylink link-up/down, MIB polling, WoL configuration, tc CBS/ETS offloads, DCB default-prio/DSCP/apptrust operations, PTP timestamping on PTP-capable chips, and suspend/resume.
