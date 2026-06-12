# Research: sources/linux/drivers/scsi/cxgbi/libcxgbi.c

## Purpose

`libcxgbi.c` is the common Chelsio iSCSI offload library shared by adapter-specific drivers. It manages cxgbi device registration, SCSI HBA creation, source-port allocation, cxgbi socket lifetime and state transitions, route-based endpoint creation, libiscsi session/connection binding, PDU receive delivery, PDU transmit SKB construction, DDP tag/page-pod reservation, connection parameters, host parameters, and transport registration.

The file deliberately leaves hardware-specific operations behind function pointers in `struct cxgbi_device`. Adapter drivers such as `cxgb4i.c` supply active-open, close, abort, TX push, RX credit, TCB setup, DDP map, and resource-release implementations.

## Important APIs and Data Structures

Exported device/HBA APIs include `cxgbi_device_register`, `cxgbi_device_unregister`, `cxgbi_device_unregister_all`, `cxgbi_device_find_by_lldev`, `cxgbi_device_find_by_netdev`, `cxgbi_device_find_by_netdev_rcu`, `cxgbi_hbas_add`, `cxgbi_hbas_remove`, `cxgbi_device_portmap_create`, and `cxgbi_device_portmap_cleanup`.

Exported socket APIs include `cxgbi_sock_established`, `cxgbi_sock_closed`, `cxgbi_sock_fail_act_open`, `cxgbi_sock_act_open_req_arp_failure`, `cxgbi_sock_rcv_abort_rpl`, `cxgbi_sock_rcv_peer_close`, `cxgbi_sock_rcv_close_conn_rpl`, `cxgbi_sock_rcv_wr_ack`, `cxgbi_sock_select_mss`, `cxgbi_sock_skb_entail`, `cxgbi_sock_purge_wr_queue`, `cxgbi_sock_check_wr_invariants`, and `cxgbi_sock_free_cpl_skbs`.

Exported libiscsi-facing APIs include `cxgbi_create_session`, `cxgbi_destroy_session`, `cxgbi_create_conn`, `cxgbi_bind_conn`, `cxgbi_ep_connect`, `cxgbi_ep_poll`, `cxgbi_ep_disconnect`, `cxgbi_conn_alloc_pdu`, `cxgbi_conn_init_pdu`, `cxgbi_conn_xmit_pdu`, `cxgbi_conn_pdu_ready`, `cxgbi_cleanup_task`, `cxgbi_parse_pdu_itt`, `cxgbi_set_conn_param`, `cxgbi_get_ep_param`, `cxgbi_set_host_param`, `cxgbi_get_host_param`, `cxgbi_get_conn_stats`, `cxgbi_attr_is_visible`, `cxgbi_iscsi_init`, and `cxgbi_iscsi_cleanup`.

Important DDP helpers are `cxgbi_ddp_ppm_setup`, `cxgbi_ddp_set_one_ppod`, `task_reserve_itt`, `task_release_itt`, and `cxgbi_ddp_reserve`. They interact with the page-pod manager from `libcxgb_ppm.h`.

Central data structures are defined in `libcxgbi.h`: `struct cxgbi_device`, `struct cxgbi_hba`, `struct cxgbi_ports_map`, `struct cxgbi_sock`, `struct cxgbi_endpoint`, `struct cxgbi_conn`, `struct cxgbi_task_data`, SKB control-block wrappers, and ISO metadata. File-local global state is `cdev_list` protected by `cdev_mutex`, `cdev_rcu_list` protected by `cdev_rcu_lock`, and a zeroed `rsvd_page` used for iSCSI padding fragments.

## Control Flow

Module initialization logs the library version, verifies that `struct sk_buff::cb` is large enough for `struct cxgbi_skb_cb`, and allocates `rsvd_page`. Exit unregisters all cxgbi devices and drops the reserved page.

Adapter drivers call `cxgbi_device_register` to allocate a `cxgbi_device` with port and HBA arrays plus optional driver-private data. The device is inserted into mutex and RCU lookup lists. They then create a source-port map, initialize function pointers, and call `cxgbi_hbas_add`, which allocates one `Scsi_Host` per port and registers it with the iSCSI transport template. Unregister removes the device from both lists, synchronizes RCU, tears down HBAs, closes port-map sockets, releases PPM resources, frees the port map, and frees the device.

Endpoint creation enters `cxgbi_ep_connect`. It resolves IPv4 or IPv6 routes, rejects multicast/broadcast/down interfaces, maps the route netdev or MAC address to a registered cxgbi device, creates a `cxgbi_sock`, allocates a source port from the adapter map, moves to `CTP_CONNECTING`, and calls the adapter's active-open function. On success it creates an `iscsi_endpoint` containing `struct cxgbi_endpoint`. Poll simply reports whether the socket is established. Disconnect detaches libiscsi callback state, destroys the endpoint, and either requests active close or closes the socket.

Socket state transitions are shared helpers for adapter CPL handlers. Establishment records TCP sequence state and moves to `CTP_ESTABLISHED`. Peer close, close replies, abort replies, and active-open failures update state, release source ports and route references, call adapter resource-release callbacks, and notify libiscsi on failure. WR acknowledgements return credits, dequeue pending work requests, update `snd_una`, and wake libiscsi transmit when possible.

PDU receive starts after the adapter queues SKBs and marks a lead SKB with `SKCBF_RX_STATUS`. `cxgbi_conn_pdu_ready` drains ready PDUs from the cxgbi receive queue, passes headers and data to `iscsi_tcp_recv_skb`, handles digest error flags, accounts received octets, returns RX credits through the adapter callback, and reports libiscsi connection failure on parse errors.

PDU transmit is a three-stage libiscsi task path. `cxgbi_conn_alloc_pdu` reserves an SKB with adapter headroom, checks SCSI scatterlists, optionally selects ISO aggregation, and reserves a DDP or non-DDP ITT tag. `cxgbi_conn_init_pdu` appends the iSCSI header, maps payload into SKB page fragments or copies it into linear headroom when needed, adds padding from `rsvd_page`, sets digest ULP mode, and fills ISO metadata for aggregated data-out. `cxgbi_conn_xmit_pdu` optionally writes DDP page pods, copies non-SCSI headers, queues the SKB to the cxgbi socket, accounts transmitted octets, and handles retryable credit failures by keeping the SKB on task data.

DDP flow is limited to SCSI read tasks. `task_reserve_itt` asks `cxgbi_ddp_reserve` to validate scatterlist alignment, reserve page pods from the PPM, DMA-map the SGL, construct a page-pod header, and either mark the map for later offload-queue writing or call the adapter map callback immediately. If DDP cannot be used, it builds a non-DDP tag. Cleanup releases page pods and DMA mappings when the task completes.

Connection/session control follows libiscsi conventions. Sessions are allocated with extra per-task cxgbi data and a TCP R2T pool. Connections are set up through `iscsi_tcp_conn_setup`, bound to endpoints, configured for DDP page size, attached back to `cxgbi_sock::user_data`, and initialized with max transmit/receive data segment sizes. Parameter setters update libiscsi state and then program adapter digest or recalculate segment bounds.

## Dependencies

This file depends on Linux SKB, crypto, scatterlist, PCI, netdevice, VLAN, IPv4/IPv6 route, neighbor, TCP, module, and SCSI/libiscsi APIs. It includes `libcxgbi.h`, which pulls in `libiscsi_tcp.h` and `libcxgb_ppm.h`.

It relies on adapter-specific callbacks installed in `struct cxgbi_device`: PPM lookup, DDP map setup/clear, digest setup, page-index setup, active open, close, abort, TX push, RX credit send, CPL SKB allocation, and offload resource release. Without those callbacks, endpoint and PDU operations cannot complete.

It also relies on iSCSI TCP core behavior: `iscsi_tcp_recv_skb`, R2T pool allocation, task allocation layout, connection binding, session setup/teardown, parameter parsing, and failure notification.

## Integration Points

`cxgbi_iscsi_init` and `cxgbi_iscsi_cleanup` are used by adapter drivers to register/unregister their `struct iscsi_transport`. The transport's method table points back to the exported functions in this file.

SCSI host integration occurs through `cxgbi_hbas_add`, where each adapter port receives an `iscsi_host_alloc` host using the adapter's `scsi_host_template`. Host sysfs parameters are served by `cxgbi_get_host_param` and `cxgbi_set_host_param`.

Networking integration occurs through route lookup and netdev-to-cxgbi-device matching. VLAN devices are normalized to real devices while preserving the VLAN device on the HBA, and lookup can fall back to MAC comparison.

The adapter driver integrates by filling `cxgbi_device` fields and callbacks. During runtime, adapter CPL handlers call socket-state and receive helpers, while common PDU transmit calls adapter callbacks to emit hardware work requests.

## Risks

Reference and lifetime management is subtle. Source-port map entries hold cxgbi socket references, ATID/TID/L2T resources hold additional references through adapter code, endpoints hold socket references, and close paths can be triggered from adapter interrupts, endpoint disconnect, unregister, or active-open failures.

The socket close state machine has many states and flags. Incorrect ordering around `CTPF_ABORT_RPL_PENDING`, `CTPF_ACTIVE_CLOSE_NEEDED`, `CTPF_LOGOUT_RSP_RCVD`, and `CTPF_OFFLOAD_DOWN` can cause duplicate close notifications, leaked resources, or aborts instead of clean closes.

DDP correctness depends on scatterlist alignment, page-pod reservation, DMA mapping, tag encoding, and cleanup symmetry. Failing after partial reservation or mapping must release PPM and DMA resources exactly once. Tags also encode libiscsi task index and session age, so tag format changes risk misrouting completions.

The PDU receive path assumes adapter handlers set SKB flags and PDU lengths consistently. Bad flag combinations can feed libiscsi the wrong header/data boundaries or cause connection failure.

Transmit retry behavior stores an SKB back in task-private data on `-EAGAIN` or `-ENOBUFS`. Any caller contract change that retries differently can double-send or leak the SKB. ISO aggregation also temporarily changes `conn->max_xmit_dlength`, so restoration paths are important.

Route and HBA matching are global to `init_net`; network namespace assumptions or hot-unplug races can affect correctness. RCU lookup protects device list traversal, but returned devices are not independently refcounted here.

## Test and Build Signals

Build signals include successful module compilation with `libcxgb_ppm`, libiscsi TCP APIs, IPv4 and optional IPv6 route APIs, and adapter callback prototypes matching `libcxgbi.h`. `BUILD_BUG_ON` at module init verifies SKB control-block storage capacity.

Transport smoke tests should show `iscsi_register_transport` success, adapter-created HBAs appearing per port, visible host and connection attributes controlled by `cxgbi_attr_is_visible`, and clean transport unregister on module removal.

Functional validation should cover endpoint connect/poll/disconnect, session and connection creation/binding, login parameter negotiation, digest enablement, max segment length negotiation, SCSI read DDP reservation and cleanup, non-DDP fallback, SCSI write/data-out transmission, RX digest error handling, connection close/logout, abort paths, and adapter unregister with active sockets.

Useful runtime signals are increasing connection stats, WR credit acknowledgements waking transmit, RX credits being returned after `copied_seq` advances, `iscsi_conn_failure` on injected protocol/digest errors, and absence of port-map leaks after repeated connect/disconnect cycles.
