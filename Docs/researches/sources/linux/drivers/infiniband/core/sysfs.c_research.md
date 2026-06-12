# Research: sources/linux/drivers/infiniband/core/sysfs.c

## Purpose

`sysfs.c` builds and manages the RDMA core sysfs interface for devices and ports. It exposes device identity, node description, per-port state, GID and PKey tables, PMA counters, hardware counters, and legacy client port attribute groups.

## Important APIs/Data Structures

- `struct ib_port` represents a port kobject with GID/PKey/counter groups and optional hardware stats.
- `struct gid_attr_group` represents `gid_attrs/{ndevs,types}` under a port.
- `struct port_table_attribute` represents indexed table files such as `gids/N` and `pkeys/N`.
- Hardware stats use `struct hw_stats_device_data`, `struct hw_stats_port_data`, and wrapper attributes with show/store callbacks.
- Public setup/teardown APIs include `ib_setup_device_attrs()`, `ib_device_release_hw_stats()`, `ib_setup_port_attrs()`, `ib_free_port_attrs()`, `ib_get_hw_stats_port()`, and client group register/unregister helpers.
- Device attribute group `ib_dev_attr_group` exposes node type, GUIDs, firmware version, and node description.

## Control Flow

Device hardware stats setup calls the provider allocator, performs an initial `get_hw_stats`, creates one sysfs file per non-optional counter plus a writable `lifespan`, and attaches the group to the device's group array. Port setup creates a `ports` kobject, queries each port, allocates an `ib_port`, creates `gids` and optional `pkeys` groups, adds per-port hardware counters when available, adds PMA counter groups when `process_mad` exists, and then creates `gid_attrs`.

Sysfs show callbacks query live port state, GID cache attributes, PKeys, PMA MAD counters, or cached hardware stats. Hardware stats are refreshed only after their lifespan expires. Teardown removes groups, deletes kobjects, clears `port_data[port].sysfs`, frees hardware stats, and releases allocated attribute arrays.

## Dependencies

- RDMA device, port, GID cache, MAD, PMA, counter, and sysfs headers.
- Kernel kobject/sysfs/device attribute APIs.
- Provider operations: `query_port`, `process_mad`, `alloc_hw_device_stats`, `alloc_hw_port_stats`, `get_hw_stats`, `modify_device`, and optional custom port groups.
- RDMA counter integration through `rdma_counter_get_hwstat_value()`.

## Integration Points

Userspace tools read these sysfs files for RDMA inventory, GID/PKey table inspection, link state, and counters. Provider drivers contribute stats and custom port groups through device ops. GID management and cache code supply the GID entries and attributes displayed here.

## Risks

- Sysfs attribute arrays are dynamically sized from device-reported table lengths and counter counts; invalid provider values can cause setup failure.
- GID reads intentionally return a zero GID for invalid entries to preserve userspace compatibility, while GID attribute reads return `-EINVAL`.
- PMA counters depend on local `process_mad`; missing or failing MAD processing removes or breaks counter reads.
- Hardware stats optional counters must appear only after required counters; the code warns if optional counters are skipped then required counters appear later.
- Kobject teardown must remove gid attrs before port kobjects to avoid dangling parent references.

## Test/Build Signals

- Build signals include the exported sysfs helper symbols resolving for RDMA core and legacy clients.
- Runtime signals include populated `/sys/class/infiniband/<dev>/ports/<port>/` trees with `gids`, `gid_attrs`, `pkeys`, `counters`, and `hw_counters` as supported.
- Tests should read all generated sysfs files, adjust `hw_counters/lifespan`, and change `node_desc` on devices that implement `modify_device`.
- Removal tests should unregister devices and verify sysfs groups disappear without kobject or refcount warnings.
