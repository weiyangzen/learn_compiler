# Research: sources/linux/net/smc/smc_llc.c

## Purpose

`smc_llc.c` implements SMC-R Link Layer Control messages. It sends, receives, queues, and processes control flows for link confirmation, alternate link add/delete, testlink keepalive, and remote RMB rkey confirmation/deletion for both SMC v1 and v2 message formats.

## Important APIs/data structures

- Message structures: `smc_llc_hdr`, confirm-link, add-link, add-link-cont, delete-link, test-link, confirm-rkey, delete-rkey, v2 add-link extension, and v2 request-add-link formats.
- `union smc_llc_msg` overlays all LLC control message variants on WR buffers.
- `struct smc_llc_qentry` records a received or locally enqueued LLC message plus its link.
- Flow APIs: `smc_llc_flow_initiate()`, `smc_llc_flow_stop()`, `smc_llc_wait()`, `smc_llc_flow_qentry_clr()`, and `smc_llc_flow_qentry_del()`.
- Send APIs: `smc_llc_send_confirm_link()`, `smc_llc_send_add_link()`, `smc_llc_send_delete_link()`, `smc_llc_send_link_delete_all()`, `smc_llc_do_confirm_rkey()`, and `smc_llc_do_delete_rkey()`.
- Link/group lifecycle APIs: `smc_llc_lgr_init()`, `smc_llc_lgr_clear()`, `smc_llc_link_init()`, `smc_llc_link_active()`, `smc_llc_link_clear()`, `smc_llc_link_set_uid()`, `smc_llc_save_peer_uid()`, and `smc_llc_eval_conf_link()`.

## Control flow

Receive work starts in `smc_llc_rx_handler()`, registered with the WR receive layer for all LLC message types. It validates length/version, copies the message into an `smc_llc_qentry`, and calls `smc_llc_enqueue()`. Responses are routed immediately to the active local flow by `smc_llc_rx_response()`. Requests are queued on `lgr->llc_event_q` and processed by `smc_llc_event_work()`.

The event handler dispatches by LLC type. Testlink requests are answered immediately. ADD_LINK and DELETE_LINK requests are assigned to the local flow and processed on add/delete work items. CONFIRM_LINK and ADD_LINK_CONT messages are delivered to a flow waiting in `smc_llc_wait()`. CONFIRM_RKEY and DELETE_RKEY remote requests run on the remote flow and update the rtoken table before sending responses.

Alternate-link setup is role-specific. The client path handles server ADD_LINK requests, initializes a new link, exchanges rkeys or parses v2 embedded rkeys, waits for confirm-link, and activates the link. The server path may initiate ADD_LINK, wait for response, ready the new QP, register buffers, exchange rkeys, confirm the link, and delete asymmetric extra links if a symmetric pair is reached. DELETE_LINK flows switch connections when possible, send required responses, clear removed links, and update link-group redundancy type.

Testlink keepalive runs as delayed work per active link. It sends TEST_LINK after receive inactivity and schedules link-down work if no response arrives.

## Dependencies

This file depends on RDMA verbs, TCP definitions, `smc.h`, `smc_core.h`, `smc_clc.h`, `smc_llc.h`, and `smc_pnet.h`. It relies on `smc_wr` send/receive slot APIs through `smc_llc.h` and on core APIs for link switching, link clearing, rtoken updates, and buffer registration.

## Integration points

- `smc_core.c` initializes LLC state during link-group and link creation and invokes LLC for link delete-all, remote rkey confirmation/deletion, link down, and local add-link triggers.
- `smc_ib.c` and core QP setup are used during add-link flows.
- `smc_pnet_find_alt_roce()` supplies alternate RoCE devices for add-link decisions.
- WR receive handler registration in `smc_llc_init()` connects LLC to inbound control WRs.

## Risks

- LLC has two flow tracks (`llc_flow_lcl` and `llc_flow_rmt`) with special concurrency rules for rkey flows; incorrect flow stop/wakeup can deadlock add-link or delete-link.
- Some unexpected parallel messages are delayed, while others are dropped; protocol ordering is sensitive.
- Add-link logic manipulates live links, QPs, MRs, rkeys, and connection switching under `llc_conf_mutex`; failures require careful partial cleanup.
- v2 messages can be larger than normal WR buffers and may use shared v2 RX buffers; copying and length calculation must remain correct.
- Testlink failure directly schedules link-down behavior, so false timeouts can force failover.

## Test/build signals

- Build should validate all LLC message structure sizes against WR buffer constraints through `BUILD_BUG_ON_MSG`.
- Runtime tests should cover confirm-link, add-link success, add-link reject, delete-link single/all, rkey confirm/delete, and testlink timeout.
- SMCv2 tests should cover request-add-link, embedded rkey arrays, shared v2 RX buffers, and gateway/direct flags.
- Fault tests should inject missing alternate paths, failed QP readiness, failed buffer registration, lost responses, and simultaneous add/delete requests.
