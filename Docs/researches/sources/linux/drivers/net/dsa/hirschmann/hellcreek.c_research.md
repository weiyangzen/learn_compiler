# Research: sources/linux/drivers/net/dsa/hirschmann/hellcreek.c

## Purpose
`hellcreek.c` is the main DSA/platform driver for Hirschmann Hellcreek TSN switches. It probes the MMIO switch core, registers the DSA switch, handles port state, VLAN isolation/filtering, FDB programming, devlink resources and regions, ethtool counters, phylink capabilities, static PTP multicast steering, and taprio/Qbv schedule offload.

## Important APIs and data structures
- `hellcreek_ds_ops` is the DSA operations table and wires the driver into bridge, VLAN, FDB, timestamp, taprio, HSR, devlink, phylink, and ethtool paths.
- `hellcreek_probe()`, `hellcreek_remove()`, and `hellcreek_shutdown()` are platform lifecycle entry points.
- `hellcreek_counter[]` maps hardware counter offsets to ethtool statistic names.
- `struct hellcreek_fdb_entry` describes hardware FDB MAC, port mask, age/static flags, blocked forwarding behavior, and priority reclassification.
- `de1soc_r1_pdata` is the platform data matched by `hirschmann,hellcreek-de1soc-r1`.
- Core helpers select ports, priorities, VLANs, counters, and time-gate domains through selector registers before reading/writing data registers.

## Control flow
Probe allocates the main `struct hellcreek`, VLAN shadow table, per-port state, per-port counters, VLAN bitmaps, delayed taprio work, and locks. It maps `tsn` and `ptp` resources, verifies module ID and readiness, detects FDB capacity, allocates/configures the DSA switch, registers it, then calls `hellcreek_ptp_setup()` and `hellcreek_hwtstamp_setup()`.

DSA setup enables the IP core, enables CPU and tunnel ports, configures global switch behavior for FDB learning/aging, OBT tagging, and length-aware shaping, installs private VLANs for standalone port isolation, sets PCP-to-TC identity mapping, marks VLAN filtering global, inserts static PTP/STP multicast FDB entries, and registers devlink resources/regions. Port enable/disable toggles `HR_PTCFG_ADMIN_EN`; STP and bridge flags update blocked, learning, and flood-filter bits.

FDB operations scan the hardware table to find an address, delete/rewrite entries to modify port masks, and expose dumps through the DSA callback. VLAN operations maintain a shadow `vidmbrcfg` table and program per-port membership; private high-numbered VLANs are reserved for standalone isolation. Taprio offload validates Qbv support and schedule constraints, programs max SDU, gate control list, cycle time, and start time, and uses delayed work when a base time is too far in the future for the hardware start window.

## Dependencies
The file depends on DSA, platform/OF, MMIO, iopoll, mutexes, bridge/VLAN APIs, ether helpers, random headers, taprio offload structures, and local `hellcreek.h`, `hellcreek_ptp.h`, and `hellcreek_hwtstamp.h`.

## Integration points
- DSA tag protocol is `DSA_TAG_PROTO_HELLCREEK`, selected by Kconfig.
- Timestamping callbacks are implemented in `hellcreek_hwtstamp.c`; PTP clock setup and time state are in `hellcreek_ptp.c`.
- Devlink resources expose VLAN and FDB occupancy; devlink regions snapshot VLAN shadow state and the hardware FDB table.
- Platform resources must include `tsn` and `ptp` MMIO ranges, and OF match data supplies `hellcreek_platform_data`.
- The DSA core calls taprio setup through `port_setup_tc`.

## Risks
- The visible snapshot uses `kzalloc_objs()` in devlink region snapshots; if that helper is not defined in this tree, it is a build failure.
- `hellcreek_port_prechangeupper()` initializes `used = true` and then uses `used = used && test_bit(...)`, which rejects only if every other user port already has the VID; if the intent is any-port conflict, this is a logic risk.
- The FDB read pointer has documented side effects and vendor workarounds; all FDB paths must hold `reg_lock` consistently.
- VLAN awareness is global, so mixed VLAN-filtering bridge setups are intentionally unsupported and can surprise users.
- Private VLAN reservation must stay aligned with DSA port numbering or standalone port separation can break.
- Taprio scheduling depends on cached PTP seconds/nanoseconds and delayed work timing; stale PTP state can arm schedules at unexpected times.
- The source contains a duplicated `.portmask` initializer in one static FDB entry; this is harmless after compilation but indicates review noise.

## Test/build signals
Build requires the Kconfig dependencies plus the Hellcreek tag protocol and helper objects. Compile/static checks should validate local allocator helpers, taprio APIs, devlink region signatures, and header macros. Runtime signals include successful module ID detection, `Switch didn't become ready` absence, DSA registration, ethtool counter reads increasing monotonically, VLAN add/delete and private VLAN isolation, FDB add/delete/dump, devlink resource occupancy and region snapshots, PTP static multicast forwarding, phylink caps matching 100M/1G platform data, and taprio replace/destroy offload with delayed start behavior.
