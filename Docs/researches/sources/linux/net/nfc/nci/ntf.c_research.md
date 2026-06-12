# Research: sources/linux/net/nfc/nci/ntf.c

## Purpose

`ntf.c` handles NCI notifications from the controller. It processes reset/credit/error notifications, RF discovery and activation notifications, RF deactivation, NFCEE discovery, protocol parameter extraction, target list maintenance, and notification dispatch by opcode.

## Important APIs and Data Structures

- Entry point: `nci_ntf_packet()`.
- Target/list APIs: `nci_clear_target_list()` and internal `nci_add_new_target()`, `nci_add_new_protocol()`, and RF parameter extraction helpers.
- Notification handlers include `nci_core_reset_ntf_packet()`, `nci_core_conn_credits_ntf_packet()`, `nci_core_generic_error_ntf_packet()`, `nci_core_conn_intf_error_ntf_packet()`, `nci_rf_discover_ntf_packet()`, `nci_rf_intf_activated_ntf_packet()`, `nci_rf_deactivate_ntf_packet()`, and `nci_nfcee_discover_ntf_packet()`.

## Control Flow

`nci_ntf_packet()` decodes the notification opcode and routes to the matching handler. RF discover notifications parse RF technology/protocol-specific parameters and append or update targets. Activation notifications extract ISO-DEP or NFC-DEP activation parameters, mark the selected target active, set data exchange connection state, and notify the NFC core. Deactivation notifications update state, clear active targets as needed, and complete pending requests or notify upper layers.

Credit notifications replenish per-connection credits and wake queued data transmission. Error notifications log or propagate failures depending on group and connection context.

## Dependencies

The file depends on NCI core structures, NFC target structures, NCI protocol constants, sk_buff parsing, endian helpers, data connection credit state, and notification completion helpers in `core.c`.

## Integration Points

`core.c` calls `nci_ntf_packet()` from RX work. Parsed targets are consumed by NFC discovery/activation operations. Credit notifications unblock `data.c`/`core.c` transmission. NFCEE notifications integrate with secure-element discovery and mode-setting flows.

## Risks

RF parameter parsing is length- and protocol-sensitive; malformed notifications can desynchronize target data if bounds checks miss a case. Target-list updates must avoid duplicate protocols and stale active indices. Credit accounting errors can deadlock data transmission. Deactivation state transitions must align with pending requests and user-visible NFC state.

## Test and Build Signals

Signals include successful parsing of NFCA/NFCB/NFCF/NFCV poll parameters, NFC-DEP and ISO-DEP activation data, multiple target discovery, credit replenishment resuming tx work, RF deactivate paths for idle/sleep/discovery, NFCEE discovery entries, and robust rejection of short notifications.
