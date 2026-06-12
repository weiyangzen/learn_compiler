# Research: sources/linux/net/nfc/hci/command.c

## Purpose

`command.c` provides the NFC HCI command helper layer. It maps logical HCI gates to pipes, sends HCP command/event messages, waits for command responses when needed, and manages administrative pipe creation, opening, closing, and clearing.

## Important APIs and Data Structures

- Public command APIs: `nfc_hci_send_event()`, `nfc_hci_send_cmd()`, `nfc_hci_send_cmd_async()`, `nfc_hci_set_param()`, `nfc_hci_get_param()`, `nfc_hci_connect_gate()`, `nfc_hci_disconnect_gate()`, and `nfc_hci_disconnect_all_gates()`.
- Internal execution helpers: `nfc_hci_execute_cmd_async()`, `nfc_hci_execute_cmd()`, and `nfc_hci_execute_cb()`.
- Pipe helpers: `nfc_hci_open_pipe()`, `nfc_hci_close_pipe()`, `nfc_hci_create_pipe()`, `nfc_hci_delete_pipe()`, and `nfc_hci_clear_all_pipes()`.
- Data structures come from `hci.h`: `struct hcp_exec_waiter`, `struct hci_create_pipe_params`, and `struct hci_create_pipe_resp`.

## Control Flow

Synchronous commands allocate an on-stack wait queue wrapper, queue an HCP command through `nfc_hci_hcp_message_tx()`, and block until `nfc_hci_execute_cb()` records the result and wakes the waiter. Asynchronous commands use the same transmit path but pass the caller callback directly.

Gate-oriented APIs first resolve `hdev->gate2pipe[gate]`; invalid mappings fail with `-EADDRNOTAVAIL`. Parameter writes allocate a temporary buffer with the register index prepended before sending `NFC_HCI_ANY_SET_PARAMETER`. Gate connection either uses fixed admin/link-management pipes, opens a supplied pipe, or creates a new admin pipe mapping before opening it and recording `hdev->pipes[]` and `gate2pipe[]`.

## Dependencies

The file depends on the local HCP definitions in `hci.h`, public NFC HCI types from `<net/nfc/hci.h>`, Linux wait queues, sk_buffs, memory allocation, and HCI constants such as admin gates, invalid pipe sentinels, and command IDs.

## Integration Points

This is the main callable command surface for HCI drivers and for `core.c` target discovery/session setup. It relies on `hcp.c` for fragmentation/transmission and on `core.c` response dispatch to complete pending commands. Its pipe maps are shared with incoming command/event handling in `core.c`.

## Risks

The synchronous wait has no local timeout; it depends on the HCP/core command timer path to invoke the callback. Pipe cleanup after a failed open can leave an inconsistent controller state if delete also fails. `nfc_hci_clear_all_pipes()` has an unresolved identity-reference TODO and a quirk path that sends no payload. Callers must not pass invalid gate indexes because direct array indexing is used.

## Test and Build Signals

Build signals include successful compilation with HCI enabled and exported symbols resolved. Runtime signals include successful device bring-up gate connection, parameter get/set completion, cleanup on connection failures, expected `-EADDRNOTAVAIL` for unmapped gates, and no leaked sk_buffs on synchronous command errors.
