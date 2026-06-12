# Research: sources/linux/drivers/net/dsa/mxl862xx/mxl862xx.h

## Purpose

This header defines the private state and small helper APIs used by the MaxLinear MxL862xx DSA driver. It describes firmware resource limits, firmware portmap manipulation helpers, per-port VLAN Filter and Extended VLAN tracking, 64-bit statistics accumulation state, and top-level switch private data.

## Important APIs/Data Structures

- `MXL862XX_MAX_PORTS`, `MXL862XX_MAX_BRIDGES`, `MXL862XX_MAX_BRIDGE_PORTS`, `MXL862XX_TOTAL_EVLAN_ENTRIES`, `MXL862XX_TOTAL_VF_ENTRIES`: resource limits used by the implementation to size arrays and allocate firmware table slices.
- `MXL862XX_FW_PORTMAP_WORDS`: number of little-endian 16-bit words used for a 128-bit firmware bridge/MDB portmap.
- `mxl862xx_fw_portmap_set_bit()`, `mxl862xx_fw_portmap_clear_bit()`, `mxl862xx_fw_portmap_is_empty()`: inline helpers for firmware-format port bitmaps.
- `struct mxl862xx_vf_vid`: software record of one VID programmed into a VLAN Filter block, including its hardware index and egress untagged state.
- `struct mxl862xx_vf_block`: per-port VLAN Filter allocation state, active scan count, block ID, and VID list.
- `struct mxl862xx_evlan_block`: per-port Extended VLAN allocation/use state, including `in_use` and `n_active` to distinguish allocated hardware from currently scanned rules.
- `struct mxl862xx_port_stats`: accumulated 64-bit stats and previous raw RMON snapshots for delta computation.
- `struct mxl862xx_port`: per-port state used by DSA callbacks, including bridge FID, flood-block bitmask, learning flag, PVID, VLAN mode, VF/EVLAN blocks, host-flood deferred work, and stats lock.
- `struct mxl862xx_priv`: switch-global private state containing the DSA switch, MDIO device, host work flags, shared drop meter, port array, DSA-bridge-to-firmware-bridge map, per-port table sizing, and delayed stats work.

## Control Flow

The header does not execute control flow directly except for the inline portmap helpers. The implementation initializes `mxl862xx_priv` during probe, fills each `mxl862xx_port`, and then uses the state across DSA setup, port setup, bridge/VLAN operations, deferred flood work, and stats polling.

VLAN control flow depends heavily on the distinction between allocated blocks and active blocks. `mxl862xx_evlan_block.allocated` records ownership of firmware resources, while `in_use` controls whether the bridge-port configuration enables the EVLAN engine. `n_active` narrows egress scan windows so stale entries are not considered. `mxl862xx_vf_block.active_count` similarly narrows VLAN Filter scans and uses a sentinel when no VID is active.

Statistics control flow stores raw previous counters next to accumulated counters. The polling worker reads hardware counters outside the spinlock, then updates accumulators and previous snapshots under `stats_lock`; DSA stats readers acquire the same lock for consistency.

## Dependencies

The header includes `<linux/mdio.h>`, `<linux/workqueue.h>`, and `<net/dsa.h>`. It also relies on kernel list, spinlock, bit, endian, and workqueue types being available through these includes and the translation units that include it. Firmware command layout definitions are not in this header; they are consumed by `mxl862xx.c` through the API and command headers.

## Integration Points

- `struct mxl862xx_priv` is attached to `dsa_switch->priv`.
- `struct mxl862xx_port` objects are indexed by DSA switch port number and used by all port callbacks.
- `bridges[]` maps `dsa_bridge.num` values to firmware bridge IDs.
- `host_flood_work` allows `port_set_host_flood` state to cross from atomic DSA context into sleepable firmware API context.
- `stats_work` integrates periodic firmware counter sampling with DSA `get_stats64`.

## Risks

- The inline portmap helpers assume callers pass valid port indices in the firmware bitmap range; there is no bounds check.
- `bridges[]` uses zero as "no firmware bridge allocated", so valid firmware bridge IDs must not collide with that sentinel for DSA-created bridges.
- Table sizing fields are global per switch and must be initialized before user-port setup allocates VF/EVLAN blocks.
- `mxl862xx_evlan_block.in_use` and `allocated` intentionally differ; confusing them could enable an empty EVLAN block and drop all traffic.
- Stats fields require consistent initialization and polling cadence; previous snapshots default to zero, so first poll accumulates current hardware values.

## Test/Build Signals

- Build signals are primarily type correctness with `mxl862xx.c`, especially endian bitmap manipulation, workqueue fields, and DSA bridge indexing.
- Runtime validation should observe correct firmware portmaps for bridge/MDB operations, proper enabling/disabling of allocated EVLAN blocks, and stable stats reads under concurrent polling.
- Tests around teardown should verify `setup_done` prevents deferred host-flood work from touching torn-down port state.
