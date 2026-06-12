# Research: sources/linux/net/nfc/nci/rsp.c

## Purpose

`rsp.c` handles NCI response packets. It parses command responses for reset/init/configuration, RF discovery control, NFCEE management, and core connection management, then updates NCI device state and completes pending requests.

## Important APIs and Data Structures

- Entry point: `nci_rsp_packet()`.
- Core response handlers include `nci_core_reset_rsp_packet()`, `nci_core_init_rsp_packet_v1()`, `nci_core_init_rsp_packet_v2()`, `nci_core_init_rsp_packet()`, and `nci_core_set_config_rsp_packet()`.
- RF/NFCEE/connection handlers include `nci_rf_disc_map_rsp_packet()`, `nci_rf_disc_rsp_packet()`, `nci_rf_disc_select_rsp_packet()`, `nci_rf_deactivate_rsp_packet()`, `nci_nfcee_discover_rsp_packet()`, `nci_nfcee_mode_set_rsp_packet()`, `nci_core_conn_create_rsp_packet()`, and `nci_core_conn_close_rsp_packet()`.

## Control Flow

`nci_rsp_packet()` decodes the response opcode and dispatches to a specific parser. Reset and init responses populate controller version, feature, buffer, routing, and supported-interface data. RF discovery responses update discovery state or complete pending requests. Connection create responses allocate/update `struct nci_conn_info` entries and record connection IDs, maximum payload, credits, destination type, and parameters. Each handler converts NCI status to Linux request completion status where appropriate.

## Dependencies

The file depends on NCI core headers, status conversion from `lib.c`, sk_buff payload layouts, connection lists in `struct nci_dev`, endian conversion, and request completion in `core.c`.

## Integration Points

`core.c` calls `nci_rsp_packet()` from RX response dispatch. Parsed init data drives later discovery and data sizing. Connection responses are consumed by `data.c` and `hci.c` when sending over RF or HCI/static connections.

## Risks

Version-specific init parsing must match NCI 1.x and 2.x layouts. Short or malformed response payloads can lead to incomplete device state if validation is insufficient. Connection create/close handlers must keep connection lists and IDs synchronized with controller state. Request completion with an incorrect status can unblock callers too early or hide controller errors.

## Test and Build Signals

Signals include reset/init completion for NCI v1 and v2 controllers, set-config status propagation, RF discovery/map/select/deactivate responses, NFCEE mode/discover responses, dynamic connection create/close list updates, and correct `nci_to_errno()` propagation on failing statuses.
