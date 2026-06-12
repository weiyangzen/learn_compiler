# Research: sources/linux/drivers/infiniband/sw/siw/siw_main.c

## Purpose
`siw_main.c` is the SIW module and device registration layer. It defines global SIW policy knobs, registers RDMA device operations, creates one SIW RDMA device per selected netdevice through RDMA link operations, manages netdevice notifications, initializes CM/TX infrastructure, and tears everything down at module unload.

## Important APIs/Data Structures
- Module parameters/policies include `zcopy_tx`, `try_gso`, `loopback_enabled`, `mpa_crc_required`, `mpa_crc_strict`, `siw_tcp_nagle`, `mpa_version`, and `peer_to_peer`.
- `siw_device_ops` is the RDMA core operation table that connects verbs, IWCM callbacks, mmap, object sizes, and QP ref callbacks to SIW implementations.
- `siw_device_create()` allocates `struct siw_device`, initializes GID/node metadata, xarrays, capability limits, lists, counters, device ops, netdevice binding, and IWARP flags.
- `siw_newlink()` implements RDMA netlink creation for link type `"siw"`.
- `siw_netdev_event()` handles netdevice unregister and address-change events for existing SIW devices.
- `siw_init_cpulist()`, `siw_get_tx_cpu()`, and `siw_put_tx_cpu()` support NUMA-aware assignment of QPs to SIW TX kthreads.
- `siw_init_module()` and `siw_exit_module()` own module lifecycle.

## Control Flow
Module init validates sendpage thresholds, builds per-node CPU masks, initializes CM, starts TX threads, registers the netdevice notifier, then registers RDMA link ops. Users create devices through RDMA link netlink; `siw_newlink()` qualifies the netdevice type, rejects duplicates, calls `siw_device_create()`, marks the name user-assigned, and registers the RDMA device. Netdevice unregister queues RDMA device unregister, while address changes dispatch port events. On unload, TX threads stop, notifiers and link ops are unregistered, RDMA devices are unregistered by driver ID, CM exits, and CPU masks are freed.

## Dependencies
The file depends on Linux module, netdevice, rtnetlink, address configuration, kthread, CPU mask/NUMA, and DMA mapping facilities, plus RDMA core APIs for `ib_device_ops`, RDMA link registration, netdevice binding, and driver unregister. It includes `siw.h` and `siw_verbs.h` to bind all SIW verbs and CM callbacks.

## Integration Points
All SIW verbs in `siw_verbs.c`, CM operations in `siw_cm.c`, QP reference lookup in `siw_qp.c`, and TX thread creation in `siw_qp_tx.c` are wired into RDMA core here. `siw_device` capability fields are later reported by query verbs and used to validate resource creation. CPU assignment here is consumed by QP creation and TX scheduling.

## Risks
Initialization ordering matters: CM and TX threads must be torn down on every partial-init failure, and link ops should not be visible before dependencies are ready. CPU masks assume `cpu_to_node()` indexes within `nr_node_ids`; hotplug/offline CPUs are handled later but bad CPU assignment can stop SQ progress. Netdevice lifetime is protected through RDMA core lookup/put APIs, and missed puts would leak devices. Static global policy values affect MPA negotiation and data-path performance but are not dynamically configurable in this file.

## Test/Build Signals
Build signals include `siw_device_ops` matching current RDMA core operation names and object-size macros. Runtime signals include module load/unload, `rdma link add type siw` success on qualified netdevices, duplicate-link rejection, loopback handling according to policy, TX thread startup on online CPUs, QP CPU assignment, netdevice unregister cleanup, and port event dispatch on MAC address changes.
