# Research: sources/linux/drivers/infiniband/core/counters.c

## Purpose

`counters.c` implements RDMA hardware counter management for QPs and ports. It supports per-port automatic counter grouping, manual counter allocation and binding by QP number, optional hardware statistic enable/disable, counter querying, historical aggregation, and per-device counter initialization/release.

## Important APIs/Data Structures

- `rdma_counter_set_auto_mode` configures per-port counter mode and auto-grouping mask.
- `rdma_counter_bind_qp_auto` binds user QPs to an existing or newly allocated auto-mode counter.
- `rdma_counter_bind_qpn`, `rdma_counter_bind_qpn_alloc`, and `rdma_counter_unbind_qpn` implement manual netlink-facing binding by QP number and counter ID.
- `rdma_counter_unbind_qp` unbinds a QP from its current counter and drops the counter reference.
- `rdma_counter_query_stats` asks the driver to update a counter's stats.
- `rdma_counter_get_hwstat_value` returns historical plus currently running counter values for a port/stat index.
- `rdma_counter_modify` enables or disables optional hardware stat counters through the driver.
- `rdma_counter_init` and `rdma_counter_release` allocate/free per-port historical stats and initialize locks.
- Core structures used include `struct rdma_counter`, `struct rdma_port_counter`, `struct rdma_hw_stats`, `struct ib_qp`, and restrack roots/entries.

## Control Flow

Mode changes start in `rdma_counter_set_auto_mode`, which verifies hardware stats support, chooses auto/manual/none based on the mask and existing counters, and updates mode under the port counter lock. Auto mode rejects unsupported masks and refuses to activate when counters are already bound.

Counter allocation uses `alloc_and_bind`. It allocates a driver counter object, initializes driver state, creates restrack metadata, allocates stats, updates the per-port counter count/mode, initializes locks and references, binds the QP through the driver callback, parents the counter restrack entry to the QP, and adds the counter to restrack.

Auto binding first skips kernel or untracked QPs, validates the port, and checks auto mode. It searches the restrack counter xarray for a counter on the same device/port matching the configured mask, currently QP type and/or PID. If found, it takes a kref and binds the QP; otherwise it allocates and binds a new auto counter.

Unbinding calls the driver unbind callback and drops the counter kref. The release callback snapshots final stats into the per-port historical accumulator, calls the driver deallocator, removes restrack, frees stats, decrements the per-port count, and resets manual mode to none when the last manual counter disappears.

Manual binding resolves the QP by restrack ID, resolves the counter by restrack ID or allocates a new one, validates kernel/user ownership and device/port matching, performs the bind, and releases restrack references. Manual unbind verifies mode, QP port, and counter ID before unbinding.

## Dependencies

- Driver operations: `counter_init`, `counter_alloc_stats`, `counter_bind_qp`, `counter_unbind_qp`, `counter_update_stats`, `counter_dealloc`, `alloc_hw_port_stats`, `modify_hw_stat`, and optional stat descriptors.
- RDMA restrack for QP and counter lookup, IDs, parent naming, add/delete, and lifetime references.
- RDMA counter UAPI definitions from `rdma/rdma_counter.h`.
- `core_priv.h` for `ib_get_hw_stats_port` and local core declarations.

## Integration Points

- Device initialization calls `rdma_counter_init`; teardown calls `rdma_counter_release`.
- QP creation or state paths can call `rdma_counter_bind_qp_auto`; QP destroy paths should call `rdma_counter_unbind_qp` with force as needed.
- Netlink/resource-management paths call manual bind/unbind, mode query, mode set, optional stat modify, and value query functions.
- Historical per-port stats make destroyed counters still contribute to aggregate hardware stat values.

## Risks

- Port indexing uses `dev->port_data[port]`; callers must pass valid RDMA ports where required.
- Auto-mode searches restrack while taking krefs; missing reference checks can race counter destruction.
- `alloc_and_bind` increments `num_counters` before binding; error paths rely on `rdma_counter_free`-like cleanup through local labels and must avoid leaking mode/count state.
- Manual binding must prevent cross-device, cross-port, and kernel/user ownership mismatches.
- Forced unbind ignores driver unbind failure for QP destruction, so hardware and software state can diverge if driver callbacks misbehave.
- `rdma_counter_init` failure cleanup is sensitive to the current port index and must free only initialized per-port stats.

## Test/Build Signals

- Build requires driver op signatures and counter/restrack structures to match RDMA core headers.
- Runtime tests should cover devices without counter support, enabling/disabling auto mode, auto binding by QP type and PID, manual allocate/bind/unbind by QP number, optional stat enable/disable, querying live stats, and verifying historical sums after QP/counter destruction.
- Error-path validation should include invalid ports, unsupported driver callbacks, raw packet QPs without raw capability, cross-port binding attempts, duplicate QP binding, and changing auto mode while counters are bound.
