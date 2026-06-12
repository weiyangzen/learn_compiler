# Research: sources/linux/drivers/net/dsa/b53/b53_priv.h

## Purpose
This header defines the private shared B53 data model and common API used by `b53_common.c` and all B53 access backends. It centralizes chip IDs, per-device state, bus operation callbacks, ARL entry conversion helpers, and exported common-driver function declarations.

## Important APIs/data structures
`struct b53_io_ops` is the backend contract: read/write callbacks for 8/16/32/48/64-bit registers, optional PHY read/write, IRQ enable/disable, PHY power hooks, phylink capability/PCS hooks, and SerDes lane/link hooks. `struct b53_device` holds DSA switch state, locks, chip metadata, enabled ports, current register page, bus/private backend data, VLAN/port state arrays, tag protocol, and PCS instances. `struct b53_port` tracks PVID/VLAN control/EEE state; `struct b53_vlan` tracks hardware VLAN membership; `struct b53_arl_entry` is the normalized forwarding table entry format.

## Control flow
Backends allocate a `b53_device` and fill `ops`; common code then uses inline `b53_read*`/`b53_write*` wrappers that lock `reg_mutex` before dispatching into backend callbacks. Chip-family predicate helpers (`is5325`, `is63xx`, `is58xx`, etc.) steer variant-specific register layouts. ARL helpers convert between raw register formats and normalized entries for each hardware family.

## Dependencies
The header depends on kernel mutex/types, phylink, etherdevice helpers, DSA, and `b53_regs.h`. Conditional reset GPIO lookup depends on BCM47XX board/NVRAM headers when that platform is enabled.

## Integration points
Every listed B53 C file includes this header. It declares the exported common API for switch allocation, detection, registration, DSA operations, bridge/VLAN/FDB/MDB/mirror hooks, port lifecycle, Broadcom header setup, EEE, and ageing time. It also provides inline remove/shutdown wrappers around DSA core helpers.

## Risks
Because `b53_device` is shared between bus backends and common code, field initialization order matters; missing chip metadata, locks, or operation callbacks can break common DSA paths. The register wrappers serialize all backend register access with one mutex, so callback implementations should not recursively enter locked wrappers. ARL conversion helpers are bit-layout-sensitive and must match the chip family selected in common code.

## Test/build signals
Build signals include all B53 backends compiling against the same callback contract and exported declarations. Runtime signals include correct chip predicate selection, successful locked register operations, ARL add/delete/dump correctness, and DSA remove/shutdown behavior through the inline wrappers.
