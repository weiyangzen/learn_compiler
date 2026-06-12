# Research: sources/linux/net/nfc/nci/hci.c

## Purpose

`hci.c` implements an HCI-over-NCI bridge. It sends HCI command/event traffic through an NCI static HCI connection, tracks host/gate/pipe mappings, handles HCP message fragmentation/reassembly, and initializes HCI sessions over NCI controllers.

## Important APIs and Data Structures

- Public APIs include `nci_hci_send_event()`, `nci_hci_send_cmd()`, `nci_hci_clear_all_pipes()`, `nci_hci_open_pipe()`, `nci_hci_set_param()`, `nci_hci_get_param()`, `nci_hci_connect_gate()`, `nci_hci_dev_session_init()`, `nci_hci_allocate()`, and `nci_hci_deallocate()`.
- `struct nci_hcp_message` and `struct nci_hcp_packet` define packed HCP-over-NCI packet layout.
- `struct nci_data` carries transmit context for NCI request execution.
- Pipe metadata lives in `ndev->hci_dev->pipes[]` and `gate2pipe[]`.

## Control Flow

Command and event senders resolve a gate to a pipe, build an HCP packet, and transmit it over the NCI HCI connection using `nci_send_data()` inside serialized NCI requests. Command send waits for response data stored by the HCP response handler. Inbound NCI data is accumulated until a complete HCP message is available, then routed by type to event, command, or response handlers.

Session initialization clears or restores pipe state, connects gates requested by the device's init data, and sets the HCI session identity. Pipe creation and deletion are admin commands over the admin pipe. Incoming admin commands update local pipe maps and reply with HCI response codes.

## Dependencies

The file depends on NCI core request/data APIs, NFC HCI constants, NCI connection management, sk_buff queues, workqueues, completions, and local NCI HCI state inside `struct nci_dev`.

## Integration Points

NCI core allocates/deallocates HCI state and dispatches static HCI connection data to `nci_hci_data_received_cb()`. Secure-element or vendor drivers can call exported HCI helpers to communicate with gates. Response and notification paths in `rsp.c` and `ntf.c` create NCI connections used by this layer.

## Risks

The bridge duplicates much of classic HCI command/pipe behavior but uses NCI request serialization and data callbacks, so races between HCI response completion and NCI data exchange completion are subtle. Fragment reassembly must validate pipe and type fields. Pipe session restoration depends on correct init data and optional controller state. Admin command handling must avoid accepting malformed pipe notifications.

## Test and Build Signals

Signals include HCI connection creation over NCI, session initialization with expected gate mappings, set/get parameter command responses, event sends, inbound HCP command/event dispatch, fragmented HCP receive reassembly, and clean deallocation with pending work cancelled.
