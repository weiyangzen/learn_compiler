# Research: sources/linux/net/nfc/hci/hcp.c

## Purpose

`hcp.c` implements HCI Control Protocol message construction and top-level receive dispatch. It fragments outgoing command/event/response payloads to match the data-link maximum and routes decoded incoming HCP messages to response, command, or event handlers.

## Important APIs and Data Structures

- `nfc_hci_hcp_message_tx()` allocates a `struct hci_msg`, fragments it into sk_buffs, fills `struct hcp_packet` headers, and queues it on `hdev->msg_tx_queue`.
- `nfc_hci_hcp_message_rx()` dispatches complete HCP messages to `nfc_hci_resp_received()`, `nfc_hci_cmd_received()`, or `nfc_hci_event_received()`.
- The implementation uses `struct hci_msg`, `struct hcp_packet`, and HCP header macros from `hci.h`.

## Control Flow

Transmit computes total HCI message length as payload plus message header. It creates one or more sk_buffs sized for NFC device headroom/tailroom and `hdev->max_data_link_payload`. The first fragment carries the HCP message header; later fragments carry continued payload bytes. The final fragment sets the chaining bit pattern in the packet header. The completed message is appended under `msg_tx_mutex` unless the HCI device is shutting down, then transmit work is scheduled.

Receive dispatch is a direct switch on HCP type. Unknown types are logged and their sk_buff is freed.

## Dependencies

The file depends on the private HCI header, `<net/nfc/hci.h>`, sk_buff allocation/queueing, HCI device state, and the transmit worker in `core.c`.

## Integration Points

Command helpers call `nfc_hci_hcp_message_tx()` for all HCI messages. `core.c` consumes the queued `struct hci_msg` objects and invokes `nfc_hci_hcp_message_rx()` after receive reassembly/decoding. Driver shutdown is honored through `hdev->shutting_down`.

## Risks

Fragment pointer advancement and header placement are protocol-sensitive. Allocation failure must purge all already-created fragments. The final-fragment header operation relies on the HCI fragment mask convention used by `core.c`; mismatches can break reassembly. Queueing after shutdown correctly rejects new messages, but callers must handle `-ESHUTDOWN`.

## Test and Build Signals

Signals include successful transmission of payloads shorter and longer than `max_data_link_payload`, correct callback behavior for command and event messages, no queued-message leaks on allocation failure, and valid receive dispatch for response, command, event, and unknown type cases.
