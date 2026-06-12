# Research: sources/linux/net/bluetooth/hci_drv.c

## Purpose

`hci_drv.c` implements the driver-private HCI packet command shim. It lets the core send `HCI_DRV_PKT` commands to a registered per-device driver command table, and lets driver handlers report command status or completion back into the normal HCI receive path using synthetic driver event packets.

## Important APIs and Data Structures

- `hci_drv_cmd_status()` allocates and injects an `HCI_DRV_EV_CMD_STATUS` packet for a driver-private command opcode and status.
- `hci_drv_cmd_complete()` allocates and injects an `HCI_DRV_EV_CMD_COMPLETE` packet with a status byte and optional return parameters.
- `hci_drv_process_cmd()` parses an incoming `struct hci_drv_cmd_hdr`, validates payload length, selects a handler, validates handler-specific data length, and calls the handler function.
- Important packet structures include `struct hci_drv_cmd_hdr`, `struct hci_drv_ev_hdr`, `struct hci_drv_ev_cmd_status`, `struct hci_drv_ev_cmd_complete`, and `struct hci_drv_handler`.
- Handler lookup uses `hdev->hci_drv`, its `common_handlers`, `specific_handlers`, and their handler counts.

## Control Flow

Command status and completion helpers allocate an SKB large enough for the driver event header plus event payload, encode little-endian opcodes and lengths, append optional return-parameter data, mark the SKB as `HCI_DRV_PKT`, and pass it to `hci_recv_frame()` so normal RX queuing, monitoring, and dispatch ownership rules apply.

`hci_drv_process_cmd()` is called from the core send path when an outgoing SKB is classified as `HCI_DRV_PKT`. It pulls the driver command header, rejects truncated packets or header length mismatches with `-EILSEQ`, derives OGF and OCF from the opcode, and handles missing driver registration by returning an unknown-command status event. Non-driver-specific opcodes index the common handler table by full opcode; driver-specific opcodes require `HCI_DRV_OGF_DRIVER_SPECIFIC` and index the specific table by OCF. Missing handlers return unknown-command status, mismatched payload sizes return invalid-parameters status, and valid handlers receive `hdev`, payload pointer, and payload length.

## Dependencies

The file depends on SKB allocation/manipulation helpers, little-endian conversion, Bluetooth logging/types, HCI packet metadata helpers, HCI opcode helpers, HCI core receive-frame injection, and the driver-private HCI definitions from `hci_drv.h`.

## Integration Points

`hci_core.c` intercepts outgoing `HCI_DRV_PKT` SKBs in `hci_send_frame()` and calls `hci_drv_process_cmd()` instead of the transport driver's `send` callback. Driver-private handlers registered in `hdev->hci_drv` implement the actual commands. Status and complete events re-enter `hci_recv_frame()`, so they share the controller's RX queue, timestamping, monitor visibility, and HCI device up/init validation.

## Risks

The handler table indexing rules are strict: common commands index by full opcode, while driver-specific commands index by OCF. Bad counts or mismatched handler layout can route to the wrong command or reject valid commands. Payload length must exactly match `handler->data_len`, so variable-length commands need a different contract before use. The completion helper calls `skb_put_data()` with `rp` and `rp_len`; callers should avoid nonzero `rp_len` with a null pointer. Synthetic event injection depends on the device being up or initializing, because `hci_recv_frame()` drops packets otherwise.

## Test and Build Signals

Build signals include successful compilation with `hci_drv.h` structures and exported symbols visible to driver code. Runtime signals include unknown-command status for unregistered or missing handlers, invalid-parameters status for wrong payload sizes, successful handler invocation with exact payloads, status/complete events visible on the HCI RX path as `HCI_DRV_PKT`, and no SKB leaks on allocation, command parsing, or handler error paths.
