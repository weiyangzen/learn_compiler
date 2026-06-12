# Research: sources/linux/drivers/net/ethernet/ibm/ehea/ehea.h

## Purpose

This header is the central internal contract for the IBM eHEA Ethernet driver. It defines driver identity, capability flags, queue sizes, bitfield helpers, core resource objects, adapter/port state, firmware-handle tracking, and the cross-file function declarations used by the eHEA implementation.

## Important APIs/Data Structures

- Driver constants include `DRV_NAME`, `DRV_VERSION`, `EHEA_CAPABILITIES`, queue limits, packet sizes, port-speed constants, multicast/broadcast registration flags, and memory-map constants such as `EHEA_BUSMAP_START`.
- `EHEA_BMASK_*` macros encode and decode IBM-style bitfields in 64-bit hypervisor registers.
- `struct hw_queue`, `struct h_epa`, `struct h_epas`, and the `ehea_bmap` hierarchy describe queue memory, mapped adapter register pages, and physical-memory bus mapping.
- `struct ehea_qp_init_attr`, `struct ehea_eq_attr`, `struct ehea_qp`, `struct ehea_cq`, `struct ehea_eq`, and `struct ehea_mr` model firmware-managed queue and memory resources.
- `struct ehea_port_res`, `struct ehea_adapter`, and `struct ehea_port` are the major runtime state containers for NAPI, queues, SKB arrays, counters, netdev state, interrupts, work items, and adapter-wide resources.
- Declared APIs are `ehea_set_ethtool_ops`, `ehea_sense_port_attr`, and `ehea_set_portspeed`.

## Control Flow

The header does not execute control flow itself, but it determines how the implementation is organized. `ehea_main.c` allocates an `ehea_adapter`, discovers logical ports into `struct ehea_port`, creates per-port `struct ehea_port_res` entries, and uses queue attributes to create QPs/CQs/EQs. `ehea_qmr.c` fills the queue and memory-region portions of these structures, while `ehea_phyp.c` consumes the bitfield helpers and attributes to talk to firmware.

## Dependencies

This header pulls in Linux module, ethtool, vmalloc, VLAN, and platform-device interfaces plus PowerPC IBM eBus and I/O access headers. It assumes the eHEA driver is built on the IBM eBus/SPARSEMEM platform selected by Kconfig.

## Integration Points

Every eHEA source file in this work item includes or depends on this header. It is the shared schema for netdev setup, ethtool operations, hypervisor resource allocation, queue polling/posting, memory registration, firmware-handle crash cleanup, and dynamic memory hotplug support.

## Risks

Changing queue limits, encoded WQE sizes, or bitfield macros affects both firmware call packing and queue walking. The adapter and port structs contain concurrency-sensitive fields used by NAPI, IRQ handlers, delayed work, reset work, and memory notifiers. The bus-map constants are tightly coupled to `SPARSEMEM` section sizing and eHEA memory-region registration.

## Test/Build Signals

Build signals are successful compilation of all eHEA objects against this shared type contract. Runtime signals include successful adapter probe, QP/CQ/EQ allocation, netdev registration, ethtool operation wiring, memory-region registration, and stable operation during memory online/offline notifications.
