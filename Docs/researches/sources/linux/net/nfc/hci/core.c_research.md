# Research: sources/linux/net/nfc/hci/core.c

## Purpose

`core.c` implements the NFC HCI core device glue between the Linux NFC stack, HCP message transport, and LLC link engines. It manages transmit/receive work queues, command response completion, HCI pipe tables, device session initialization, target discovery, data exchange, device registration, and failure propagation.

## Important APIs and Data Structures

- Exported helpers include `nfc_hci_result_to_errno()`, `nfc_hci_reset_pipes()`, `nfc_hci_reset_pipes_per_host()`, `nfc_hci_sak_to_protocol()`, `nfc_hci_target_discovered()`, `nfc_hci_allocate_device()`, `nfc_hci_free_device()`, `nfc_hci_register_device()`, `nfc_hci_unregister_device()`, clientdata helpers, `nfc_hci_driver_failure()`, and `nfc_hci_recv_frame()`.
- Worker paths: `nfc_hci_msg_tx_work()` serializes outgoing HCI messages and pending commands; `nfc_hci_msg_rx_work()` dispatches non-response incoming messages.
- `hci_nfc_ops` adapts HCI to generic `struct nfc_ops`.
- HCI state is stored in `struct nfc_hci_dev` fields such as `pipes`, `gate2pipe`, `llc`, `msg_tx_queue`, `cmd_pending_msg`, timers, and receive fragment queues.

## Control Flow

Outgoing HCI messages are queued as `struct hci_msg` fragments. The transmit worker sends all fragments through `nfc_llc_xmit_from_hci()`, then either frees fire-and-forget messages or stores command messages as `cmd_pending_msg` with a completion timer. Responses are dispatched immediately in receive context to unblock waiting command callers; commands and events are queued to `msg_rx_work` so their handlers can safely issue additional commands.

Device bring-up calls optional driver `open`, starts LLC, initializes the HCI session, sends an end-operation event, runs driver `hci_ready`, and reads version registers. Shutdown stops LLC, closes the driver, and resets pipe maps. Target discovery handles Type A directly by reading ATQA, SAK, and UID parameters, delegates non-core gates to driver hooks, and reports targets through `nfc_targets_found()`.

## Dependencies

The file depends on public NFC and HCI headers, local HCP definitions, the local/public LLC APIs, sk_buff queues, workqueues, timers, mutexes, and driver-provided `struct nfc_hci_ops` callbacks.

## Integration Points

Generic NFC operations call into `hci_nfc_ops`, while HCI command helpers in `command.c` depend on response completion in this file. `hcp.c` delivers decoded HCP messages to `nfc_hci_resp_received()`, `nfc_hci_cmd_received()`, and `nfc_hci_event_received()`. LLC engines call `nfc_hci_recv_from_llc()` for inbound frames and `nfc_hci_llc_failure()` for link failures.

## Risks

Command serialization depends on `msg_tx_mutex`, timer state, and `cmd_pending_msg` ownership; races here can drop callbacks or double-free sk_buffs. Fragment reassembly assumes a single in-progress HCP fragmented message queue. Incoming admin notifications validate only basic lengths and pipe bounds before mutating pipe tables. Session restoration depends on optional driver persistence and the configured session ID.

## Test and Build Signals

Useful signals include HCI module build, LLC registration during `subsys_initcall`, clean NFC device registration/unregistration, command timeout behavior, target discovery for Type A/B and driver-specific gates, sk_buff leak checks around fragment reassembly, and successful suspend-like teardown with queued commands receiving `-ESHUTDOWN`.
