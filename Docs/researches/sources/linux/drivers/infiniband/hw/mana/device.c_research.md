# Research: sources/linux/drivers/infiniband/hw/mana/device.c

## Purpose
This file is the auxiliary-bus entry point for the MANA RDMA provider. It allocates the RDMA device, installs operation tables, queries capabilities, creates RNIC adapter resources, maps netdevices to IB ports, registers the IB device, and tears everything down.

## Important APIs/data structures
- `mana_ib_dev_ops` is the main `ib_device_ops` table for verbs operations.
- `mana_ib_stats_ops`, `mana_ib_device_stats_ops`, and `mana_ib_dev_dm_ops` are capability-dependent ops tables.
- `mana_ib_probe()` and `mana_ib_remove()` are auxiliary driver callbacks.
- `mana_ib_netdev_event()` updates RDMA port netdevice bindings on upper-device changes.
- `mana_id_table` binds to `mana.rdma` and `mana.eth`.

## Control flow
Probe allocates `struct mana_ib_dev`, installs base ops, sets RDMA core identity fields, initializes the QP xarray, then branches by RNIC versus Ethernet-backed mode. RNIC mode queries adapter caps, creates EQs, creates an RNIC adapter, discovers ports, binds primary netdevices, configures MAC addresses in firmware, and registers a netdevice notifier. Ethernet mode queries parent Ethernet caps. Both modes create the AV DMA pool and register the IB device. Remove drains GSI sends for RNIC, unregisters the IB device, destroys the AV pool, notifier, RNIC adapter, EQs, xarray, and RDMA device.

## Dependencies
The file depends on the MANA auxiliary device layer, GDMA context, parent MANA netdevice state, RDMA core object-size macros, netdevice notifier APIs, DMA pools, counters, and every provider function declared in `mana_ib.h`.

## Integration points
This is the central integration point with RDMA core and the auxiliary bus. It wires all listed MANA implementation files into `ib_device_ops` and connects RNIC firmware state to Linux netdevices through `ib_device_set_netdev()`.

## Risks
Probe has many staged resources, so cleanup labels must stay aligned with allocation order. Netdevice notifier registration is RNIC-only and must be unregistered only when registered. Multi-port support is capability-gated; port count and netdevice arrays must match parent MANA state. Remove drains GSI SQs before unregistering to avoid leaving pending completions.

## Test/build signals
Build confirms all ops symbols resolve. Runtime signals include successful auxiliary probe, `ib_register_device()` creating `mana_%d` or `manae_%d`, capability queries succeeding, EQ/RNIC adapter creation on RNIC devices, and clean unload without xarray or notifier leaks.
