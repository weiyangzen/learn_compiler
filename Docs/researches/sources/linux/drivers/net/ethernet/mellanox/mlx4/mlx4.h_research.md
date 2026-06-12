# Research: sources/linux/drivers/net/ethernet/mellanox/mlx4/mlx4.h

## Purpose

`mlx4.h` is the private core header for the mlx4 low-level driver. It defines the internal state containers, hardware context layouts, resource tables, multifunction/SR-IOV bookkeeping, command-channel structures, steering and multicast data structures, macros, constants, and cross-file prototypes used by the mlx4 core implementation.

The header is not just declarations; it documents the internal ownership model of the driver. `main.c` relies on it for lifecycle state and resource tables, while `mcg.c` relies on it for multicast group layouts and steering lists.

## Important APIs and Data Structures

- Driver identity and capability constants: `DRV_NAME`, `DRV_VERSION`, `DRV_NAME_FOR_FW`, MGM size limits, HCR/communication offsets, command timeouts, and resource-type enums.
- Command virtualization: `struct mlx4_vhcr`, `struct mlx4_vhcr_cmd`, `struct mlx4_cmd_info`, command cleanup flags, `mlx4_cmd_init()`, `mlx4_cmd_cleanup()`, `mlx4_cmd_use_events()`, `mlx4_cmd_use_polling()`, and wrapper prototypes.
- Allocation primitives: `struct mlx4_bitmap`, `struct mlx4_buddy`, `struct mlx4_icm_table`, bitmap APIs, and zone allocator APIs.
- Hardware context structures: `struct mlx4_mpt_entry`, `struct mlx4_eq_context`, `struct mlx4_cq_context`, `struct mlx4_srq_context`, `struct mlx4_mgm`, and set-port contexts.
- Resource tables: `struct mlx4_uar_table`, `struct mlx4_mr_table`, `struct mlx4_cq_table`, `struct mlx4_eq_table`, `struct mlx4_srq_table`, `struct mlx4_qp_table`, and `struct mlx4_mcg_table`.
- Multifunction state: `struct mlx4_slave_state`, `struct mlx4_vport_state`, `struct mlx4_vf_admin_state`, `struct mlx4_vf_oper_state`, `struct mlx4_resource_tracker`, `struct mlx4_mfunc_master_ctx`, and `struct mlx4_mfunc`.
- Port and steering state: `struct mlx4_port_info`, `struct mlx4_sense`, `struct mlx4_steer`, `struct mlx4_promisc_qp`, `struct mlx4_steer_index`, MAC/VLAN/RoCE GID tables, and `struct mlx4_port_map`.
- Core aggregate: `struct mlx4_priv`, which embeds `struct mlx4_dev` and all private driver subsystems.
- Logging and utility APIs: `mlx4_priv()`, `mlx4_dbg()`, `mlx4_err()`, `mlx4_info()`, `mlx4_warn()`, `set_param_l/h()`, `get_param_l/h()`, and `mlx4_tlock()`.

## Control Flow

The header itself does not execute, but its declarations define the flow contract between driver modules. `struct mlx4_priv` is allocated as devlink private state in `main.c`; `mlx4_priv(dev)` recovers it from the embedded public `struct mlx4_dev`.

Initialization order follows the table declarations: UAR/PD/XRCD/MR/MCG/EQ/CQ/SRQ/QP tables are initialized through prototypes in this header and later cleaned up in reverse. Command state in `struct mlx4_cmd` controls whether firmware commands use polling or event completions. Multifunction state in `struct mlx4_mfunc` is set up before slave/master command routing and resource tracking can operate.

Steering flow uses the `struct mlx4_mcg_table` mutex/bitmap/table and the `struct mlx4_steer` list arrays. `main.c` allocates and initializes `priv->steer`; `mcg.c` mutates the lists while programming MGM/AMGM entries defined by `struct mlx4_mgm`.

Port lifecycle uses `struct mlx4_port_info` for per-port devlink/sysfs state plus MAC, VLAN, and RoCE GID tables. Port sensing uses `struct mlx4_sense` delayed work state and the prototypes for `mlx4_start_sense()`, `mlx4_stop_sense()`, and `mlx4_do_sense_ports()`.

## Dependencies

The header depends on Linux mutexes, radix trees, rbtrees, timers, semaphores, workqueues, interrupts, spinlocks, devlink, rwsem, auxiliary bus, and notifier infrastructure. It imports public mlx4 headers for device, driver, doorbell, and command definitions, plus local `fw_qos.h`.

Within this subset, `main.c` and `mcg.c` are direct consumers. `mlx4_en.h` is a sibling client-facing Ethernet header that includes public mlx4 headers rather than this private header, but it integrates with the core through public APIs declared here or in public headers.

## Integration Points

- Firmware commands: the command wrapper prototypes provide master-side VF command mediation for memory, EQ, CQ, SRQ, QP, port, VLAN, stats, flow steering, and access-register operations.
- Resource management: bitmap, buddy, ICM, and zone allocator declarations form the allocator substrate for QP/CQ/SRQ/MR/UAR and counter-like resources.
- Device registration: `mlx4_adev_init()`, `mlx4_register_device()`, `mlx4_unregister_device()`, and `mlx4_dispatch_event()` connect the core to upper auxiliary mlx4 consumers.
- SR-IOV: slave state, VF admin/oper state, resource tracker, communication channel, and FLR/event work structures support PF-master/VF-slave operation.
- Port and network configuration: MAC/VLAN/RoCE GID tables, set-port contexts, port type helpers, and bonding/port-map prototypes support Ethernet/IB mode changes and HA behavior.
- Error recovery: catastrophic error and crdump prototypes are used by PCI error handling and devlink snapshot flows in `main.c`.

## Risks

- Many structs mirror firmware ABI layouts and use packed or endian-specific fields. Changing field order, alignment, or types can break command mailbox compatibility.
- `struct mlx4_priv` is a large shared state object. Lifecycle code must preserve `dev->persist` across `mlx4_clean_dev()` and must avoid stale pointers into cleared private state.
- The header exposes many cross-file internals, so changes to prototypes or fields can cause broad compile failures across core, Ethernet, and IB modules.
- Multifunction resource tracking mixes locks, rbtrees, per-slave lists, quotas, and command wrappers. Locking or ownership mistakes can leak VF resources or allow one function to affect another.
- Constants such as MGM size, QPN masks, command offsets, and communication-channel offsets are hardware contracts; mismatches can be difficult to detect at compile time.
- Inline parameter packing helpers assume 32-bit low/high halves of a `u64` command parameter; incorrect use can silently send malformed firmware commands.

## Test/Build Signals

- Build signals include successful compilation of all mlx4 core objects that consume this header, especially files that instantiate firmware context structs or command wrappers.
- ABI-sensitive tests should validate sizeof/offset assumptions for `struct mlx4_mgm`, `struct mlx4_mpt_entry`, EQ/CQ/SRQ contexts, VHCR command layout, and set-port contexts where applicable.
- Runtime signals include successful probe, command-channel initialization, resource allocation/free, VF command mediation, multicast attach/detach, port changes, and error recovery.
- Concurrency tests should focus on resource tracker locking, MCG mutex use, command context locking, port/bond mutexes, and cleanup while events or work items are pending.
