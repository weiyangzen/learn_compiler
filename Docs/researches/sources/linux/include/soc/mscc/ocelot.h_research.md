# Research: sources/linux/include/soc/mscc/ocelot.h

## Purpose
Declares the Microchip/Microsemi Ocelot switch core data model, register namespace, register access macros, port/switch state structures, and public helper APIs used by DSA, switchdev, PTP, VLAN, FDB, QoS, devlink, MAC merge, and phylink integration.

## Important APIs/Data Structures
The header defines PGID constants and iteration macros, target/register/regfield enums, PTP pin/tag-prefix enums, operation callbacks in `struct ocelot_ops`, VLAN/VCAP/PSFP/policer/LAG/mirror/MM/timestamp structures, central `struct ocelot_port`, and central `struct ocelot`. Register macros wrap indexed/global/replicated regmap access. Public APIs cover low-level MMIO/regmap access, packet injection/extraction, hardware init/deinit, DSA CPU-port assignment, watermarks, ethtool stats, bridge/VLAN/STP/FDB/MDB/LAG/mirror/policer/flower operations, devlink shared-buffer support, serdes and phylink, MAC table operations, MRP optional stubs, MAC merge, mqprio, and PLL init.

## Control Flow
A platform driver fills an `ocelot` instance with regmaps, maps, ports, ops, and capabilities, initializes register fields and switch core, then exposes per-port operations through DSA or switchdev. Packet I/O uses injection/extraction groups with locks. Bridge/VLAN/FDB callbacks update PGID, MAC, VLAN, and forwarding-domain state. PTP and timestamp paths maintain clock and skb tracking, while stats work periodically reads hardware counters.

## Dependencies
Includes PTP, timestamping, VLAN, regmap, and DSA headers, and refers to many networking types supplied by those headers and other kernel networking headers. Optional MRP functions depend on `CONFIG_BRIDGE_MRP`.

## Integration Points
This is the main shared interface between Ocelot silicon-specific drivers and the common switch library. It integrates hardware register access with Linux DSA/switchdev, devlink, ethtool, phylink, tc flower, taprio/mqprio, PSFP, PTP, and MAC merge features.

## Risks
The struct is large and shared across drivers, so field ownership and locking are critical. PGID programming affects forwarding isolation and flooding, while FDB/VLAN/bridge state must stay synchronized with Linux bridge state. PTP timestamp logic uses spinlocks and in-flight skb accounting; packet extraction/injection also requires correct locking. Optional feature stubs return `-EOPNOTSUPP` and callers must handle that.

## Test/Build Signals
Build signals include Ocelot common library, DSA, and platform drivers compiling with optional MRP on/off. Runtime signals include switch init/reset, port link up/down through phylink, packet injection/extraction, VLAN/FDB/MDB/LAG operations reflecting in forwarding, stats and PTP timestamps updating, devlink shared-buffer queries working, and optional MRP returning support or `-EOPNOTSUPP` as configured.
