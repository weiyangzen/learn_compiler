# Research: sources/linux/kernel/cgroup/rdma.c

## Purpose
This file implements the RDMA cgroup controller. It limits RDMA resources per cgroup and per RDMA device, accounting resources such as HCA handles and HCA objects hierarchically.

## Important APIs and Data Structures
Key structures are `struct rdma_cgroup`, `struct rdmacg_device`, `struct rdmacg_resource_pool`, and `struct rdmacg_resource`. A pool connects one cgroup to one RDMA device and stores max and usage for each `enum rdmacg_resource_type`. Exported APIs include `rdmacg_try_charge()`, `rdmacg_uncharge()`, `rdmacg_register_device()`, and `rdmacg_unregister_device()`. The controller registers `rdma_cgrp_subsys`.

## Control Flow
RDMA device drivers register devices into the global `rdmacg_devices` list. On resource allocation, `rdmacg_try_charge()` gets current's RDMA cgroup css, walks up the hierarchy, creates missing per-device pools, and increments usage if all max limits allow it. On failure it uncharges already-charged ancestors and drops the css reference. `rdmacg_uncharge()` walks the hierarchy and decrements usage, freeing idle pools whose limits are all `max`.

Userspace writes `rdma.max` as `device resource=value ...`. The write path parses the device name, parses resource assignments such as `hca_handle=10` or `hca_object=max`, finds the registered device, creates the pool if needed, and updates limits. Reads of `rdma.max` and `rdma.current` iterate registered devices and print max or usage values for each resource.

## Dependencies
The file depends on RDMA cgroup headers, cgroup core, cgroup css lifetime, kernfs cftypes, seq_file output, string matching and parser helpers, and a global `rdmacg_mutex` that protects both device and pool lists.

## Integration Points
RDMA core or device code calls the exported register/unregister and charge/uncharge APIs around RDMA object lifetime. The cgroup controller exposes `max` and `current` on both legacy and default hierarchies. Device unregister removes the device from user-visible lists and frees all pools after the driver has destroyed resources.

## Risks
The controller assumes drivers unregister only after resources are destroyed and no new resources can be created. Pool lifetime is protected by a single mutex; missed locking can corrupt cgroup or device lists. Charge failures must undo partial hierarchical usage and release the css reference. Limit parsing is per-device, so stale device names return `-ENODEV` and malformed resource strings return errors.

## Test and Build Signals
Build coverage requires RDMA cgroup support and RDMA resource type definitions. Runtime tests should register fake or real RDMA devices, write `rdma.max`, read `rdma.current`, charge and uncharge each resource type in nested cgroups, trigger limit failures and rollback, unregister devices with idle and active pools, and run with lockdep to catch mutex violations.
