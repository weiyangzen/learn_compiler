# Research: sources/linux/drivers/net/dsa/lan9303-core.c

## Purpose
This file is the shared DSA core for SMSC/Microchip LAN9303-family three-port switches. It owns device reset and identification, indirect access to switch-fabric registers and PHY registers, DSA operation callbacks, phylink integration, ethtool counters, forwarding database handling, multicast database handling, STP state handling, and the exported probe/remove/shutdown entry points used by bus-specific wrappers.

## Important APIs/Data Structures
- `lan9303_register_set` exports the allowed regmap access ranges used by the I2C and MDIO front ends.
- `lan9303_indirect_phy_ops` exports PHY access through the LAN9303 PMI indirect registers for buses that cannot directly address the embedded PHYs.
- `lan9303_probe()`, `lan9303_remove()`, and `lan9303_shutdown()` are the public lifecycle API declared in `lan9303.h`.
- `lan9303_switch_ops` implements DSA hooks for setup, tagging, PHY access, port enable/disable, bridge join/leave, STP, FDB, MDB, and statistics.
- `lan9303_phylink_mac_ops` forces xMII-port speed, duplex, and pause settings.
- `lan9303_mib[]` maps ethtool statistic names to per-port switch counter offsets.
- The ALR cache in `struct lan9303` stores static MAC entries so multi-port static FDB/MDB membership can be merged before programming hardware.

## Control Flow
`lan9303_probe()` initializes mutexes, requests the optional reset GPIO, toggles reset, performs a dummy byte-order read, checks `HW_CFG_READY`, validates the chip ID, disables packet processing on user ports, discovers the PHY address strap, and registers a DSA switch. DSA setup requires port 0 as CPU port, disables virtual PHY turbo mode, configures special LAN9303 tagging, isolates external ports from each other, enables the CPU port, and traps IGMP to port 0. Port enable adds a VLAN ID matching the port to the conduit device and enables MAC RX/TX; disable removes that VLAN, disables MAC processing, and powers down the PHY.

## Dependencies
The core depends on regmap, DSA, phylink, phylib MII definitions, GPIO consumers, bridge/VLAN helpers, and the LAN9303 public type definitions from `<linux/dsa/lan9303.h>`. It expects a bus wrapper to populate `chip->dev`, `chip->regmap`, and `chip->ops` before calling `lan9303_probe()`.

## Integration Points
I2C and MDIO wrappers reuse this file through the exported lifecycle and register-access symbols. The DSA core calls into the LAN9303 tagger via `DSA_TAG_PROTO_LAN9303`. Bridge, VLAN, FDB, MDB, and STP events are translated to ALR entries, mirror mode, port-state registers, and conduit VLAN membership. Ettool and phylink integration expose counters and link configuration to standard networking users.

## Risks
The device can arbitrate for I2C after reset while loading EEPROM, so reads use retry and long readiness polling. Switch and PHY operations share indirect registers and depend on mutex serialization. The hardware ALR has limited entries, so static FDB/MDB additions can return `-ENOSPC`. Port separation relies on mirror and port-state programming; writing STP state while not bridged would break isolation, so `is_bridged` gates that path. The core recognizes LAN9303 and LAN9354 IDs while the MDIO wrapper also matches other LAN935x compatibles, making ID support a point to verify when extending devices.

## Test/Build Signals
Useful build coverage includes the LAN9303 core together with both I2C and MDIO bus wrappers. Runtime signals include successful chip revision logging, DSA registration, port 0 CPU-port validation, stable reset/EEPROM polling, correct `lan9303` tag traffic, FDB/MDB add/delete/dump behavior, bridge join/leave isolation changes, STP transitions, and ethtool counter reads.
