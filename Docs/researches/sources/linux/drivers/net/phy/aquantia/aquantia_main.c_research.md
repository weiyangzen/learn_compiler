# Research: sources/linux/drivers/net/phy/aquantia/aquantia_main.c

## Purpose

This file is the main Aquantia PHY driver. It registers many AQ/AQR PHY IDs, manages autonegotiation, link status, interface mode discovery, rate matching, downshift, interrupts, firmware fingerprinting, statistics, suspend/resume, LED callbacks, and optional hwmon setup.

## Important APIs/Data Structures

- `aqr_driver[]` is the central `struct phy_driver` table for AQ1202, AQ2104, AQR105, AQR106, AQR107, AQCS109, AQR405, AQR111 variants, AQR112, AQR412 variants, AQR113/114/115 variants, and AQR813.
- `struct aqr107_priv` from `aquantia.h` stores SGMII stat shadows, firmware fingerprint, LED polarity state, global system configuration, and reset timing flags.
- Shared callbacks include `aqr_config_aneg`, `aqr_config_intr`, `aqr_handle_interrupt`, `aqr_read_status`, `aqr_gen1_read_status`, `aqr_gen2_read_status`, `aqr107_get_tunable`, and `aqr107_set_tunable`.
- `aqr107_probe()` allocates private data, loads firmware, and probes hwmon.

## Control Flow

Probe allocates state, calls firmware loading, then registers hwmon if available. Config init waits for firmware reset completion, optionally builds a firmware fingerprint, sets default downshift, applies MDI ordering, restores LED polarity, and for newer generations reads per-speed global system configuration into `possible_interfaces`. Status flow reads partner advertisement and MDIX, then derives host interface and speed from vendor registers; gen2 status also sets pause-based rate matching from saved system config.

## Dependencies

The driver depends on phylib Clause 45 helpers, Aquantia helper files, firmware loading, optional hwmon, LED callbacks, Open Firmware properties, MDIO MMD access, ethtool tunables/statistics, and bitfield helpers.

## Integration Points

Integration occurs through phylib driver callbacks, LED/hwmon subsystems, firmware and NVMEM properties, and device-tree properties such as `marvell,mdi-cfg-order`. Phylink consumes `possible_interfaces`, `get_rate_matching`, `inband_caps`, and `config_inband`.

## Risks

Generation-specific behavior is dense: older AQ devices use simpler status paths while gen2+ depend on firmware global config registers. Firmware fingerprint translation special-cases AQR412C 10G-QXGMII. Reset completion and global config polling can time out. Downshift and EEE/rate matching behavior can affect link establishment if mismatched with MAC expectations.

## Test/Build Signals

Build signal is `CONFIG_AQUANTIA_PHY` linking the complete `aquantia.o`. Runtime signals include firmware load or reset-complete success, correct interface mode selection for each media speed, downshift tunable operation, interrupt-driven state changes, ethtool SGMII counters, LED controls, and hwmon registration when configured.
