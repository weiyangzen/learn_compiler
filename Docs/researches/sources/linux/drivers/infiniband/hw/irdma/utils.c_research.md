# Research: sources/linux/drivers/infiniband/hw/irdma/utils.c

## Purpose

`utils.c` provides shared support code for the irdma RDMA driver. It is not a single subsystem; it collects hardware register helpers, ARP/address-notifier handling, CQP request management, QP/CQ/SRQ destroy helpers, iWARP exception-queue helpers, periodic hardware statistics collection, PBLE memory management, work-scheduler IDs, QP event delivery, and software-generated flush completions.

The file is the bridge between high-level verbs/lifecycle code and lower-level shared-code hardware operations. Many functions allocate or populate a `struct irdma_cqp_request`, fill the `cqp_cmds_info` union, and submit it through `irdma_handle_cqp_op()`.

## Important APIs/Data Structures

- `irdma_arp_table()` and `irdma_add_arp()` maintain `rf->arp_table`, `rf->allocated_arps`, and `rf->next_arp_index` under `rf->arp_lock`.
- `wr32()`, `rd32()`, and `rd64()` are thin MMIO accessors over `struct irdma_hw::hw_addr`.
- Network notifier entry points are `irdma_inetaddr_event()`, `irdma_inet6addr_event()`, `irdma_net_event()`, and `irdma_netdevice_event()`.
- CQP request lifecycle APIs include `irdma_alloc_and_get_cqp_request()`, `irdma_put_cqp_request()`, `irdma_free_cqp_request()`, `irdma_cleanup_pending_cqp_op()`, and `irdma_handle_cqp_op()`.
- CQP command wrappers include `irdma_cqp_sds_cmd()`, `irdma_cqp_qp_suspend_resume()`, `irdma_cqp_cq_create_cmd()`, `irdma_cqp_qp_create_cmd()`, `irdma_cqp_qp_destroy_cmd()`, `irdma_cqp_gather_stats_cmd()`, `irdma_cqp_stats_inst_cmd()`, `irdma_cqp_ceq_cmd()`, `irdma_cqp_aeq_cmd()`, `irdma_cqp_ws_node_cmd()`, and `irdma_ah_cqp_op()`.
- Reference helpers `irdma_qp_add_ref()`, `irdma_qp_rem_ref()`, `irdma_cq_add_ref()`, and `irdma_cq_rem_ref()` coordinate table removal and completion signaling.
- IEQ/PUDA helpers include `irdma_ieq_check_mpacrc()`, `irdma_ieq_get_qp()`, `irdma_send_ieq_ack()`, `irdma_puda_ieq_get_ah_info()`, `irdma_ieq_update_tcpip_info()`, and `irdma_puda_get_tcpip_info()`.
- PBLE helpers include `irdma_prm_add_pble_mem()`, `irdma_prm_get_pbles()`, `irdma_prm_return_pbles()`, `irdma_pble_get_paged_mem()`, and `irdma_pble_free_paged_mem()`.
- Flush-completion helpers use `struct irdma_cmpl_gen` lists in `struct irdma_cq` and produce synthetic `struct irdma_cq_poll_info` entries.

## Control Flow

Network address changes enter through the notifier functions. The handlers normalize VLAN devices to the real netdev, locate the irdma `ib_device`, update the ARP cache through `irdma_manage_arp_cache()` or `irdma_add_arp()`, notify connection-management code with `irdma_if_notify()`, and emit `IB_EVENT_GID_CHANGE` when local GIDs change.

CQP command submission follows a common pattern: allocate a request, fill `request->info`, set a scratch pointer to the request, call `irdma_handle_cqp_op()`, then drop the request reference. `irdma_handle_cqp_op()` rejects operations during reset, posts the low-level CQP command through `irdma_process_cqp_cmd()`, optionally waits in `irdma_wait_event()`, reports critical errors, and manages request references. `irdma_wait_event()` polls CQP completions, extends the timeout threshold for deferred completions, and requests a device reset on timeout or selected hardware error codes.

QP termination control starts timers with an extra QP reference. `irdma_terminate_done()` transitions the QP to error once, removes hash-table state when needed, deletes the timer if completion arrived before timeout, and disconnects CM state. The timer callback calls the same completion path and drops the timer-held QP reference.

Resource teardown helpers clean hardware and software state in ordered stages. QP free paths clean IEQ state, deallocate push pages, remove QoS/work-scheduler participation, free QP numbers or GSI/vport resources, and release DMA/WRID memory. CQ/SRQ destroy wrappers submit destroy CQP commands and free backing resources in callers.

IEQ/PUDA parsing branches by hardware generation. Gen1 parses Ethernet/IP/TCP headers from a full frame, including VLAN headers. Later generations use fixed TCP/IP offsets and metadata supplied in completion info. Parsed fields populate PUDA buffer pointers, sequence numbers, lengths, VLAN state, and source MAC data.

Statistics are periodically refreshed by a timer. Gen1 reads mapped hardware registers directly; Gen2+ submits a CQP stats gather command. Both paths call `sc_vsi_update_stats()` through `irdma_process_stats()`.

`irdma_generate_flush_completions()` produces artificial completions when a QP is flushed and hardware CQEs are not available. It drains SQ/RQ ring tails under CQ and QP locks, appends generated completion nodes to the relevant CQ, and invokes the CQ completion handler if the CQ was armed. If real CQEs still exist, it reschedules delayed cleanup work.

## Dependencies

- Includes `main.h`, which provides the driver object model, conversion helpers, CQP definitions, CM helpers, and hardware shared-code declarations used throughout.
- Uses Linux networking APIs for notifiers, netdev/VLAN handling, IPv4/IPv6 address lists, neighbors, and Ethernet helpers.
- Uses RDMA core APIs for `ib_device_get_by_netdev()`, `ib_dispatch_event()`, `rdma_vlan_dev_real_dev()`, and IB event structures.
- Uses kernel primitives: spinlocks, refcounts, completions, wait queues, timers, workqueues, DMA mapping, vmalloc/vfree, bitmaps, and CRC32C.
- Calls lower-level irdma shared-code functions such as `irdma_process_cqp_cmd()`, `irdma_sc_cqp_cleanup_handler()`, `irdma_sc_poll_for_cqp_op_done()`, `irdma_sc_add_mcast_grp()` indirectly through CQP or helper wrappers, and ring/CQ helpers such as `IRDMA_RING_MORE_WORK()` and `irdma_uk_cq_empty()`.

## Integration Points

- `verbs.c` uses the CQP wrappers for QP/CQ/SRQ/AH/MR operations and calls `irdma_generate_flush_completions()` from delayed flush work.
- Connection-management code is integrated through `irdma_if_notify()`, `irdma_find_node()`, `irdma_cm_disconn()`, `irdma_send_ack()`, `irdma_send_reset()`, and close/terminate paths.
- Virtual-channel integration appears in Gen3 GSI QP free paths via `irdma_vchnl_req_del_vport()`.
- Hardware stats feed RDMA core stats exposed by `verbs.c`.
- PBLE manager functions are used by memory registration and queue-memory setup paths in `verbs.c`.
- The QP/CQ reference helpers are registered into iWARP `ib_device_ops` and are also used internally by timers and teardown.

## Risks

- CQP request lifetime is refcounted and shared with completion scratch pointers; missed `put` calls or stale scratch entries can leak requests or wake waiters incorrectly.
- Timeout handling can request a device reset. Incorrect threshold values from virtual-channel capabilities or hardware attributes could cause premature or delayed resets.
- Network notifier code assumes correct netdev-to-ibdev matching and correct endian conversion for IPv4/IPv6 addresses; mistakes affect ARP cache consistency and RoCE/iWARP reachability.
- `irdma_get_qp()` indexes `qp_table[qpn]` after only range checking; callers rely on the table entry being valid or externally synchronized.
- Generated flush completions mutate SQ/RQ tails and list state under nested locks; ordering errors can duplicate or lose completions.
- PBLE bitmap accounting depends on `pble_shift` and chunk size alignment. Bad inputs can corrupt free counts or return overlapping PBLE ranges.
- Gen1 versus later PUDA parsing differs substantially; hardware-generation checks must stay aligned with completion formats.

## Test/Build Signals

- Build coverage should compile this file with iWARP, RoCE, Gen1, Gen2, and Gen3 feature combinations because many branches are hardware-generation dependent.
- Runtime signals include CQP timeout/reset logs, CQP critical error logs, address-notifier debug logs, stats timer behavior, and generated completion debug logs.
- Functional coverage should exercise IPv4/IPv6 address add/delete, neighbor updates, QP/CQ create/destroy, QP terminate timeout, CQ flush generation, stats gather, PBLE allocation/return, and PUDA IEQ parsing.
- No standalone tests are defined in this file; validation is via kernel build, RDMA verbs tests, traffic tests, and device reset/error-path tests.
