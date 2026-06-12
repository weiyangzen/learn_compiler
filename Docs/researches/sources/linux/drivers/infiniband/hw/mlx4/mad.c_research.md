# Research: sources/linux/drivers/infiniband/hw/mlx4/mad.c

## Purpose
`mad.c` implements mlx4 management datagram handling for InfiniBand and RoCE ports. It wraps firmware `MAD_IFC` commands, registers MAD send agents, processes incoming MADs, synthesizes RDMA core events from subnet-management changes, forwards traps, and provides the SR-IOV QP0/QP1 tunneling path that lets VFs exchange SMI/GSI MADs through the PF.

## Important APIs/Data Structures
- `mlx4_MAD_IFC()` is the central firmware command wrapper. It builds input/output command mailboxes, adds optional receive-context metadata from `ib_wc`/GRH, selects native versus wrapped command mode, and copies the 256-byte response MAD.
- `mlx4_ib_process_mad()` is the RDMA-core `process_mad` operation. It routes InfiniBand traffic to `ib_process_mad()` and RoCE or slave PMA counter queries to `iboe_process_mad()`.
- `mlx4_ib_mad_init()` and `mlx4_ib_mad_cleanup()` register and unregister SMI/GSI send agents per InfiniBand port and manage cached SM address handles.
- `mlx4_ib_send_to_slave()` and `mlx4_ib_send_to_wire()` are the two SR-IOV tunnel directions: wire-to-VF and VF-to-wire.
- `mlx4_ib_init_sriov()` and `mlx4_ib_close_sriov()` initialize/tear down multifunction demux state, alias GUID service, sysfs, CM paravirtualization, and per-port tunnel contexts.
- `struct mlx4_mad_rcv_buf`, `struct mlx4_mad_snd_buf`, `struct mlx4_tunnel_mad`, and `struct mlx4_rcv_tunnel_mad` define DMA buffers for real SQPs and tunnel QPs.
- `struct mlx4_ib_demux_ctx` and `struct mlx4_ib_demux_pv_ctx`, declared in `mlx4_ib.h`, are the per-port and per-slave tunnel state used throughout this file.

## Control Flow
Normal MAD processing starts in `mlx4_ib_process_mad()`. InfiniBand MADs pass through `ib_process_mad()`, which filters supported management classes/methods, optionally captures the previous LID, calls `mlx4_MAD_IFC()`, snoops successful subnet-management SETs with `smp_snoop()`, applies node-description overrides for non-slave functions, and returns reply/consumed/failure flags to the MAD layer. RoCE and slave PMA paths use `iboe_process_mad()` to answer PMA class-port and counter queries from mlx4 flow-counter state.

Port management changes arrive from `main.c` through `handle_port_mgmt_change_event()`. The handler decodes EQE subtypes for port info, P_Key table, GUID info, and SL-to-VL map changes. It updates cached SM AHs and subnet prefixes, dispatches RDMA events, refreshes GUID caches, notifies slaves, propagates P_Key events, and updates the cached SL-to-VL table. Older devices without port-management-change events rely on `smp_snoop()` to synthesize the same effects from observed SMP SETs.

SR-IOV tunnel setup is staged by `mlx4_ib_init_sriov()`: slaves only announce tunnel mode, while the master initializes CM paravirtualization, slave node GUIDs, alias GUID service, sysfs, per-port demux contexts, multicast group handling, and master SQP resources. `do_slave_init()` in `main.c` later queues `mlx4_ib_tunnels_update_work()` for active slaves. Creation allocates DMA rings, CQs, PDs, QP0/QP1 as needed, transitions QPs to RTS, posts receive buffers, and arms CQs. Completion workers demultiplex received wire MADs to slaves or multiplex tunnel MADs to the wire, then repost receive buffers and free transmit AHs.

## Dependencies
This file depends on RDMA MAD, SMI, SA, PMA, AH, CQ, QP, and cache services; mlx4 firmware command mailboxes; mlx4 core event and SR-IOV helpers; DMA mapping/sync APIs; workqueues; spinlocks; and shared mlx4_ib structures/prototypes in `mlx4_ib.h`. It calls multicast and CM paravirtualization hooks implemented outside this file through the prototypes in the header.

## Integration Points
`main.c` installs `mlx4_ib_process_mad()` in `ib_device_ops`, calls `mlx4_ib_mad_init()` after device registration, calls `mlx4_ib_init_sriov()` during probe, calls cleanup functions during remove/error unwind, and forwards core mlx4 port-management events into `handle_port_mgmt_change_event()`. `mcg.c` uses `mlx4_ib_send_to_wire()`, `mlx4_ib_send_to_slave()`, and `mlx4_ib_get_new_demux_tid()` for multicast SA request aggregation. Query code in `main.c` uses `mlx4_MAD_IFC()` for node, port, GID, P_Key, and SL-to-VL data. Alias GUID, CM, sysfs, QP, CQ, and AH modules are connected through header declarations.

## Risks
The tunnel path has many lifetime edges: CQ callbacks queue work while teardown marks `is_going_down`, flushes workqueues, destroys QPs, unmaps DMA buffers, and frees AHs. A missed state transition or missing workqueue flush can produce use-after-free. Transmit ring accounting relies on unsigned head/tail deltas and completion delivery; lost completions can exhaust the ring. P_Key index translation must distinguish physical and virtual indices correctly or VFs can receive invalid partition access. TID rewriting embeds slave IDs in MAD transaction IDs, so incorrect restoration or validation can misroute responses. RoCE demux depends on valid GRH parsing and slave GID lookup, including bonded-port fallback. Port-management event synthesis can double-notify or miss updates if firmware capability flags are interpreted incorrectly.

## Test/Build Signals
Build signals are successful compilation with RDMA MAD APIs, mlx4 command helpers, tunnel QP create flags, and the shared `mlx4_ib.h` structures. Runtime signals include successful MAD agent registration, `MAD_IFC` responses for node/port/GID/P_Key queries, correct LID/GID/P_Key/client-reregister event dispatch, working PMA counter responses on Ethernet ports and slave PMA paths, SR-IOV tunnel QP creation/teardown for active slaves, VF SMI/GSI MAD forwarding in both directions, multicast and CM handler consumption behavior, and clean remove/error unwind without CQ worker or DMA lifetime warnings.
