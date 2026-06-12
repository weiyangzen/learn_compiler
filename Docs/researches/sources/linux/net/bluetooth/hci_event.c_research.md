# Research: sources/linux/net/bluetooth/hci_event.c

## Purpose

`hci_event.c` is the Bluetooth HCI event receive-side dispatcher. It validates incoming HCI event packets, routes command completion/status and asynchronous events to opcode/subevent-specific handlers, updates `struct hci_dev` and `struct hci_conn` state, reports state changes to the management layer, and wakes pending HCI request callbacks.

The file covers BR/EDR controller events, LE meta events, connection lifecycle events, authentication and pairing events, discovery and advertising reports, command-complete side effects, command-status failure cleanup, and newer ISO/CIS/BIS/BIG paths.

## Important APIs and Data Structures

- Entry point: `hci_event_packet(struct hci_dev *hdev, struct sk_buff *skb)` consumes one HCI event skb, records `hdev->recv_event`, demultiplexes the event, completes pending request callbacks, frees the skb, and increments `hdev->stat.evt_rx`.
- Dispatch tables:
  - `hci_ev_table[U8_MAX + 1]` maps event codes to normal or request-completing handlers with minimum and maximum payload lengths.
  - `hci_le_ev_table[U8_MAX + 1]` maps LE meta subevents to LE handlers.
  - `hci_cc_table[]` maps command-complete opcodes to `hci_cc_*` handlers and response-size constraints.
  - `hci_cs_table[]` maps command-status opcodes to `hci_cs_*` cleanup handlers.
- Payload helpers: `hci_ev_skb_pull()`, `hci_cc_skb_pull()`, and `hci_le_ev_skb_pull()` wrap `skb_pull_data()` and log malformed event variants.
- Command lifecycle helpers: `hci_cmd_complete_evt()`, `hci_cmd_status_evt()`, `hci_cc_func()`, `handle_cmd_cnt_and_timer()`, and `hci_get_cmd_complete()` update command credits, request completion callbacks, and command queue progress.
- Connection handlers include `hci_conn_complete_evt()`, `hci_conn_request_evt()`, `hci_disconn_complete_evt()`, `hci_auth_complete_evt()`, `hci_encrypt_change_evt()`, `hci_sync_conn_complete_evt()`, `le_conn_complete_evt()`, `hci_le_cis_established_evt()`, and BIG/BIS/PA sync handlers.
- Discovery and advertising helpers include `hci_inquiry_*_evt()`, `hci_extended_inquiry_result_evt()`, `process_adv_report()`, `hci_le_adv_report_evt()`, `hci_le_ext_adv_report_evt()`, pending advertising report storage, and `clear_pending_adv_report()`.
- Security/pairing helpers include link-key request/notify, PIN code request, IO capability exchange, user confirmation/passkey events, LE LTK request, OOB data handling, encryption key-size reading, and key type/security-level mapping.

## Control Flow

`hci_event_packet()` first verifies the HCI event header, clones the skb into `hdev->recv_event`, checks whether the event matches the currently pending request skb, optionally clones a pristine `orig_skb` for request callbacks, strips `HCI_EVENT_HDR_SIZE`, and calls `hci_event_func()`.

`hci_event_func()` looks up the event code in `hci_ev_table`, enforces `min_len`, warns on payloads over `max_len`, pulls the fixed portion of the payload, and invokes either a normal handler or a request-aware handler. Command complete events run through `hci_cmd_complete_evt()`, which extracts the opcode, dispatches through `hci_cc_table`, updates command credits/timers, completes request state, and queues `cmd_work` when command credits and queued commands allow. Command status events run through `hci_cmd_status_evt()`, dispatch `hci_cs_table`, update credits/timers, and complete failed or non-special requests.

Asynchronous handlers usually lock `hdev` with `hci_dev_lock()`, look up or create `struct hci_conn` objects, update flags/state, send follow-up HCI commands, notify protocol callbacks such as `hci_connect_cfm()`, `hci_disconn_cfm()`, `hci_auth_cfm()`, `hci_encrypt_cfm()`, and emit management notifications. Connection complete paths guard against repeated complete events by rejecting events for connections whose handle is already set.

LE meta events enter `hci_le_meta_evt()`, which can complete pending LE-specific request events, then dispatches to `hci_le_ev_table`. LE advertising reports normalize and trim EIR/advertising data, resolve identity addresses using IRKs, trigger pending auto-connect work when appropriate, merge advertising and scan response data, and report findings through `mgmt_device_found()`. LE connection complete events funnel into `le_conn_complete_evt()`, which clears advertising state, resolves addresses, sets handles, updates passive scanning, creates debugfs/sysfs connection state, starts remote-feature reading, and removes pending LE actions.

Security flow is event driven. BR/EDR link-key and IO capability events choose reply or negative-reply commands based on stored keys, bondable/pairable policy, MITM requirements, OOB data, debug-key policy, and Secure Connections mode. LE LTK requests validate stored LTK metadata, reply with the key, or send negative reply. Encryption/key-refresh events update authentication, encryption, AES-CCM, FIPS, and security-level flags before notifying upper layers or disconnecting on failures.

## Dependencies

The file includes unaligned access helpers, crypto comparison, Bluetooth core and management headers, debugfs helpers, codec helpers, SMP definitions, Microsoft vendor event handling, and EIR parsing. It relies heavily on declarations and data structures from `hci_core.h`, including `struct hci_dev`, `struct hci_conn`, command queue fields, connection hash helpers, device flags, link-key/OOB/LTK storage, advertising instances, pending LE connection/report lists, and workqueue objects.

It calls into management APIs such as `mgmt_device_found()`, `mgmt_device_connected()`, `mgmt_device_disconnected()`, `mgmt_auth_failed()`, pairing/user prompt notifications, advertising removal notifications, and wake-reason constants. It also integrates with SMP/IRK helpers, ISO setup/path helpers, debugfs/sysfs connection registration, HCI command send paths, and controller quirk/capability predicates.

## Integration Points

- HCI core receive path hands event skbs to `hci_event_packet()`.
- HCI request and command queue code depends on command complete/status handling to release `HCI_CMD_PENDING`, restore command credits, fire request callbacks, and schedule more commands.
- Connection-oriented upper layers depend on `hci_connect_cfm()`, `hci_disconn_cfm()`, `hci_auth_cfm()`, `hci_encrypt_cfm()`, `hci_key_change_cfm()`, and `hci_sco_setup()` calls from these handlers.
- The management socket layer receives discovery, connection, advertising, pairing, key, wake, and disconnection notifications from this file.
- LE passive scanning and auto-connect behavior is coordinated with pending LE connection parameters and reject/accept lists.
- ISO users depend on CIS/BIS/BIG/PA sync events to create, confirm, reject, or tear down ISO HCI connections and data paths.
- Vendor-specific events are delegated through the `HCI_EV_VENDOR` table entry to `msft_vendor_evt`.

## Risks

Length handling is security critical because controller events are untrusted. The dispatch helpers enforce fixed minimum lengths, but many variable-length handlers must also validate flexible-array sizes and remaining skb length before iterating. Mistakes here can become out-of-bounds reads or malformed-event state corruption.

Connection state transitions are sensitive to duplicate or out-of-order controller events. Several handlers explicitly reject repeated complete events because setting handles twice can corrupt kernel connection state. Changes around `HCI_CONN_HANDLE_UNSET`, `BT_CONFIG`, `BT_CONNECTED`, `BT_CLOSED`, or deferred `BT_CONNECT2` states need careful review.

Locking discipline matters: most connection and device mutations require `hdev->lock`, and `hci_store_wake_reason()` documents that requirement. Follow-up HCI commands are often sent while state is locked, so changes must preserve existing lock and workqueue expectations.

Security policy is distributed across pairing, key, OOB, encryption, and LTK handlers. Regressions can weaken MITM/FIPS/security-level enforcement, accept null/debug/unauthenticated keys incorrectly, mishandle Secure Connections Only mode, or fail to disconnect on encryption failures.

Discovery and advertising report coalescing can drop, duplicate, or misattribute devices if address resolution, pending scan response state, direct advertising checks, Mesh exceptions, or passive-scan filters are changed incorrectly.

Command-credit handling is fragile. Incorrect `ncmd` handling, delayed work cancellation, or request completion can stall the command queue or falsely complete synchronous command users.

## Test and Build Signals

Build coverage should include Bluetooth core with BR/EDR, LE, management, SMP, ISO, vendor-event, debugfs/sysfs, and relevant controller quirk combinations. Compile warnings around flexible array sizing, unaligned access, or enum/opcode additions are meaningful.

Runtime signals include successful controller initialization command sequences, stable command queue progress under `cmd_work`, no "Malformed Event" or unexpected length logs for valid controllers, correct inquiry/LE scan results in mgmt events, successful BR/EDR and LE connection setup/teardown, correct pairing/user prompt behavior, and no duplicate-handle error logs under normal operation.

Focused behavioral tests should exercise malformed/truncated event packets, unknown command-complete opcodes, command status failures for create/connect/auth/encrypt paths, duplicate connection-complete events, passive-scan auto-connect, IRK/RPA resolution, link-key/zero-key rejection, LE LTK reply/negative reply, encryption key-size reads, and CIS/BIS/BIG establishment/loss paths.
