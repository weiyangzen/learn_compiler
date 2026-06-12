# Research: sources/linux/drivers/char/agp/isoch.c

## Purpose
`isoch.c` implements AGP 3.5 isochronous transfer setup. It computes and programs per-device bandwidth, payload, and request queue allocations for AGP 3.x bridges and masters when the bridge reports minor version 3.5 or later.

## Important APIs and Data Structures
- `struct agp_3_5_dev` represents one AGP-capable device behind the bridge, storing list linkage, capability offset, measured max bandwidth, and `struct pci_dev *`.
- Helper list routines are `agp_3_5_dev_list_insert()` and `agp_3_5_dev_list_sort()`.
- The main exported entry point is `agp_3_5_enable(struct agp_bridge_data *bridge)`.
- Internal heavy lifting is split between `agp_3_5_isochronous_node_enable()` and `agp_3_5_nonisochronous_node_enable()`.

## Control Flow
- `agp_3_5_enable()` walks PCI devices, finds AGP-capable devices on the relevant path, and decides whether isochronous support is enabled in bridge/device status.
- If isochronous mode is active, `agp_3_5_isochronous_node_enable()` sorts devices by advertised bandwidth, reads bridge and device NISTAT/NICMD status, computes aggregate requirements, checks feasibility, distributes leftover transactions/queue slots, and writes the resulting NICMD/AGPCMD values back.
- If isochronous mode is not active, `agp_3_5_nonisochronous_node_enable()` programs a simpler request-queue layout without the bandwidth math.
- Error exits occur when total required bandwidth, transaction count, or queue depth exceed bridge capability.

## Dependencies
- Uses PCI capability/config-space access, linked lists, slab allocation, and AGP core data structures from `agp.h`.
- Called from `agp_generic_enable()` in `generic.c` only for AGP 3.5 bridges.

## Integration Points
- This file is not a standalone driver; it is a capability-specific extension layer for the generic AGP enable path.
- Its output directly affects the bridge and every AGP 3.x master device by programming AGP NICMD/command registers.

## Risks
- The arithmetic is spec-driven and dense; off-by-one or ordering mistakes would misallocate isochronous resources across devices.
- The implementation depends on probing and programming multiple devices in a consistent topology order, which is fragile in the face of odd bridge/device reporting.
- Failure cases abort enablement for the node, so a capability mismatch can disable high-speed AGP operation entirely.

## Test/Build Signals
- The file exports no module init path; it is only exercised when AGP 3.5 bridges use `agp_generic_enable()`.
- Runtime signal is mainly whether AGP 3.5 bridges complete enablement without logging bandwidth/request queue errors.
- There is no self-test; validation would require hardware that exposes AGP 3.5 isochronous features.
