# Research: sources/linux/net/nfc/hci/hci.h

## Purpose

`hci.h` is the private NFC HCI core header. It defines on-wire HCP packet layouts, command wait state, queued HCI message state, admin-pipe payload layouts, header macros, HCP type constants, generic command IDs, admin command IDs, and generic response codes.

## Important APIs and Data Structures

- `struct hcp_message` and `struct hcp_packet` describe packed HCP message and packet headers.
- `struct hcp_exec_waiter` carries synchronous command completion state.
- `struct hci_msg` represents a queued outgoing HCI message with fragment queue, callback, response-wait flag, and timeout delay.
- Admin payload structs include `hci_create_pipe_params`, `hci_create_pipe_resp`, `hci_delete_pipe_noti`, and `hci_all_pipe_cleared_noti`.
- HCP helpers include `HCP_HEADER()`, `HCP_MSG_GET_TYPE()`, and `HCP_MSG_GET_CMD()`.
- Internal prototypes expose `nfc_hci_hcp_message_tx()` and `nfc_hci_hcp_message_rx()`.

## Control Flow

Transmit code builds `struct hcp_packet` instances using the header macros and queues them in `struct hci_msg`. Receive code decodes `hcp_message.header` back into type and instruction, then dispatches through the HCP receive prototype. Command code uses the admin structs as payloads for create/delete/clear pipe flows.

## Dependencies

The header depends on `<net/nfc/hci.h>` for HCI device and callback types, Linux sk_buff declarations through included public headers, and shared NFC HCI constants.

## Integration Points

It is included by `command.c`, `core.c`, and `hcp.c`. The structures form the private ABI among command construction, HCP fragmentation, message queueing, and response/event dispatch inside the HCI implementation.

## Risks

The packed layouts mirror protocol wire format, so field order and sizes are compatibility-sensitive. The `NFC_HCI_FRAGMENT` mask is used both for continuation detection and pipe extraction; misuse can corrupt reassembly. The response-code mapping is intentionally small, so unsupported result codes may collapse to generic failure.

## Test and Build Signals

Build signals include all HCI C files compiling with consistent structure definitions and no packed-layout warnings. Runtime signals are correct HCP type/instruction decoding, valid admin pipe payload lengths, and successful command completion across fragmented and unfragmented HCP messages.
