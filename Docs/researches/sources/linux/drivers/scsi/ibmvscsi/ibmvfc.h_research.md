# Research: sources/linux/drivers/scsi/ibmvscsi/ibmvfc.h

## Purpose

`ibmvfc.h` defines the protocol constants, packed wire structures, queue formats, state enums, runtime objects, and logging/trace helpers used by the IBM POWER Virtual Fibre Channel client driver. It is the contract between `ibmvfc.c`, the Linux SCSI/FC subsystems, and the VIOS/hypervisor protocol messages exchanged over CRQ and sub-CRQ queues.

The header is intentionally dense: it contains both on-wire Management Datagram and FCP command layouts and in-kernel bookkeeping structures for hosts, targets, events, event pools, queues, and channel groups.

## Important APIs and Data Structures

Global configuration constants define default timeouts, queue depths, target and LUN limits, discovery threads, driver identity, multiqueue defaults, migration policy defaults, and trace sizing. `IBMVFC_NUM_INTERNAL_REQ` and `IBMVFC_NUM_INTERNAL_SUBQ_REQ` reserve event-pool slots for management, error recovery, passthrough, and discovery work.

Protocol enums classify CRQ validity values, CRQ init messages, transport events, command status categories, fabric-mapped errors, VIOS errors, MAD opcodes, FC reason/type/explain codes, response flags, command flags, FCP task attributes, TMF flags, async events, async link/fpin status, target actions, host actions, host states, queue message formats, and SCSI/NVMe protocol channel groups.

Packed MAD structures describe the VIOS protocol:

- `struct ibmvfc_mad_common` is the shared header with version, opcode, status, length, and tag.
- `struct ibmvfc_npiv_login_mad`, `struct ibmvfc_npiv_login`, `struct ibmvfc_npiv_login_resp`, and `union ibmvfc_npiv_login_data` define NPIV login request/response data and capabilities.
- `struct ibmvfc_discover_targets` and `struct ibmvfc_discover_targets_entry` define target discovery buffers.
- `struct ibmvfc_port_login`, `struct ibmvfc_process_login`, `struct ibmvfc_query_tgt`, `struct ibmvfc_move_login`, and `struct ibmvfc_implicit_logout` define target login, validation, move, and logout operations.
- `struct ibmvfc_tmf` defines VIOS task-management/cancel MADs.
- `struct ibmvfc_passthru_mad` and related passthrough IU structures support FC ELS/CT passthrough and internal ADISC.
- `struct ibmvfc_channel_enquiry`, `struct ibmvfc_channel_setup_mad`, `struct ibmvfc_channel_setup`, and `struct ibmvfc_connection_info` define multiqueue channel negotiation.

FCP I/O structures are `struct ibmvfc_fcp_cmd_iu`, `struct ibmvfc_fcp_rsp`, `union ibmvfc_fcp_rsp_data`, and `struct ibmvfc_cmd`. `struct ibmvfc_cmd` includes both legacy `v1` layout and `v2` layout with an additional reserved field for adapters that handle virtual-fabric WWPNs.

Runtime structures are `struct ibmvfc_target`, `struct ibmvfc_event`, `struct ibmvfc_event_pool`, `struct ibmvfc_queue`, `struct ibmvfc_channels`, and `struct ibmvfc_host`. These are the central in-memory model for target state, in-flight work, queue resources, multiqueue channel groups, and host lifecycle.

## Control Flow

The header encodes the state/action vocabulary that `ibmvfc.c` uses. `enum ibmvfc_host_state` tracks coarse adapter state: no CRQ, initializing, active, halted, link down, link dead, and host offline. `enum ibmvfc_host_action` defines the worker-thread agenda: reset, reenable, NPIV logout/login, query, target deletion, target allocation, and target initialization.

Target login and removal are represented by `enum ibmvfc_target_action`. Targets move from no action to init/init-wait while MADs are in flight, or into logout/delete states when link events, rport removal, or reinitialization require cleanup.

I/O control flow uses `struct ibmvfc_event`: events are allocated from a `struct ibmvfc_event_pool`, initialized with a CRQ format and callback, copied into DMA-backed `union ibmvfc_iu` storage, and linked on the owning `struct ibmvfc_queue` sent list until completion. The `free` and `active` atomics distinguish free, in-flight, completing, and completed states.

Queue flow is abstracted by `struct ibmvfc_queue`. The same structure can represent the main CRQ, async CRQ, or a sub-CRQ depending on `enum ibmvfc_msg_fmt` and `union ibmvfc_msgs`. For sub-CRQs, the structure also stores hypervisor cookies, IRQ numbers, hardware queue IDs, and an IRQ handler.

Multiqueue control flow is grouped under `struct ibmvfc_channels`, which stores the allocated sub-CRQs, desired/active/max queue counts, protocol type, and target discovery DMA buffer.

## Dependencies

This header depends on Linux list and type definitions plus `scsi/viosrp.h` for `struct srp_direct_buf`. It also references kernel types declared by included users or broader kernel headers, including SCSI LUNs, SCSI sense buffer size, DMA addresses, completions, timers, spinlocks, mempools, krefs, FC rports, SCSI hosts, tasklets, work structs, and wait queues.

All protocol structures that cross the hypervisor interface use fixed-width big-endian types such as `__be16`, `__be32`, and `__be64`, and most are marked `__packed` and aligned to 4 or 8 bytes. This makes layout compatibility with firmware and VIOS part of the header's ABI.

The header is consumed directly by `ibmvfc.c`; it is not a public UAPI header. Its constants also align with SCSI/FC core concepts such as FCP response flags, FC classes, FC port roles, and task-management functions.

## Integration Points

`IBMVFC_NAME`, `IBMVFC_DRIVER_VERSION`, and `IBMVFC_DRIVER_DATE` feed module identity and logging. Default constants back module parameters in `ibmvfc.c`.

MAD opcode definitions integrate with VIOS protocol handling. Login capabilities such as `IBMVFC_CAN_USE_CHANNELS`, `IBMVFC_CAN_SEND_VF_WWPN`, `IBMVFC_CAN_SUPPORT_CHANNELS`, `IBMVFC_HANDLE_VF_WWPN`, `IBMVFC_CAN_FLUSH_ON_HALT`, and `IBMVFC_CAN_SUPPRESS_ABTS` drive conditional behavior in command layout, channel setup, and task-management requests.

CRQ and async event structures integrate with VIO/hypervisor queue pages. `struct ibmvfc_crq`, `struct ibmvfc_sub_crq`, and `struct ibmvfc_async_crq` are read and written by firmware and must match the expected ring entry format.

`struct ibmvfc_host` embeds the SCSI host pointer and FC-facing data, making it the bridge between Linux host operations and IBMVFC protocol state. `struct ibmvfc_target` stores FC transport identifiers used to create or update remote ports. The logging macros use kernel device logging and are called throughout the implementation.

Trace structures and `ibmvfc_create_trace_file` / `ibmvfc_remove_trace_file` macros integrate with the optional `CONFIG_SCSI_IBMVFC_TRACE` sysfs binary trace feature.

## Risks

The packed wire structs are layout-sensitive. Reordering fields, changing alignment, or replacing big-endian types with CPU-native types would break communication with VIOS or corrupt DMA payloads.

Several structures combine wire format and runtime state in close proximity. For example, `union ibmvfc_iu` must be large enough and aligned for all MAD and command variants, while `struct ibmvfc_event` carries both a CRQ entry and a transfer IU pointer. Any new IU must be checked against event-pool allocation size and DMA assumptions.

The `struct ibmvfc_cmd` dual-layout `v1`/`v2` union is selected dynamically based on login capabilities. Incorrect capability checks can cause the driver and adapter to disagree about where the FCP IU and response live.

`IBMVFC_NUM_INTERNAL_REQ` depends on `disc_threads`, a module parameter defined in the implementation file. That macro is used for event-pool sizing and login `max_cmds` negotiation, so changes to discovery concurrency must preserve reserved event capacity.

State enums are enforced procedurally in `ibmvfc.c`, not by type restrictions. Adding actions or states requires auditing host and target transition helpers, worker wake conditions, reset paths, and completion handlers.

`volatile` appears in CRQ ring entries to reflect device-updated memory, but ordering still relies on explicit memory barriers in the implementation. Any ring-access change must preserve those barriers.

## Test and Build Signals

The header is compiled when `CONFIG_SCSI_IBMVFC` builds `ibmvfc.o`. Trace declarations are conditional on `CONFIG_SCSI_IBMVFC_TRACE`; when disabled, trace file creation/removal macros compile to no-ops.

Build validation should catch missing type dependencies, packed-structure syntax issues, duplicate enum names, and format mismatches in the implementation. Because the protocol structures are firmware-facing, a successful compile is not enough; runtime validation should include NPIV login, target discovery, normal I/O, BSG passthrough, error recovery, and multiqueue channel setup.

Useful runtime signals include correct login capability negotiation, FC host identity matching the login response, target rports populated from service parameters, CRQ/sub-CRQ completions resolving event tags, sysfs trace availability when tracing is enabled, and stable behavior across partition migration or link events.
