# Research: sources/linux/include/net/bluetooth/hci_drv.h

## Purpose

This header defines an HCI driver command channel for commands handled by kernel HCI drivers rather than by the Bluetooth controller firmware. It specifies driver command/event framing, common status codes, the read-info command, and handler tables.

## Important APIs/Data Structures

`struct hci_drv_cmd_hdr` and `struct hci_drv_ev_hdr` frame driver commands and events with opcode and length. Event payloads include command status and command complete. `struct hci_drv_rp_read_info` reports a driver name and a variable list of supported commands. `struct hci_drv_handler` maps a command to a function and expected data length, while `struct hci_drv` groups common and driver-specific handler arrays. APIs include `hci_drv_cmd_status`, `hci_drv_cmd_complete`, and `hci_drv_process_cmd`.

## Control Flow

An HCI driver command skb is parsed by `hci_drv_process_cmd`, which selects a common or driver-specific handler based on opcode grouping and validates data length. Handlers return status or complete data through the event helper APIs. Command status and complete events are then routed back through HCI event/monitor mechanisms by implementation code.

## Dependencies

The header depends on Bluetooth common definitions, HCI core type names, HCI packet definitions, packed integer types, and skbuff command transport. It is intended for use from `struct hci_dev` via the `hci_drv` pointer in `hci_core.h`.

## Integration Points

HCI core attaches a `struct hci_drv` to `hci_dev`. HCI monitor definitions include driver TX/RX packet opcodes, and HCI sockets/control paths can carry these driver commands. The read-info command gives generic clients a way to discover driver-level command support.

## Risks

Variable-length command completion data and supported command arrays require strict length validation. Driver-specific opcodes can have different meanings across drivers, so users must rely on read-info discovery. Handler tables must remain valid for the lifetime of the registered driver object.

## Test/Build Signals

Build signals include HCI core and driver-command capable transports. Runtime signals include processing read-info, invalid opcode/status handling, command-complete event formatting, driver-specific handler dispatch, and monitor visibility for HCI driver packets.
