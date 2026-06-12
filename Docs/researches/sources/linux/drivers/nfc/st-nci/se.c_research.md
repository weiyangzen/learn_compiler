# Research: sources/linux/drivers/nfc/st-nci/se.c

## Purpose

This file implements secure-element and HCI-over-NCI support for ST-NCI controllers. It discovers HCI pipes, manages UICC/eSE activation, handles APDU and connectivity events, exposes secure-element I/O, and initializes timers for activation and APDU wait-time recovery.

## Important APIs/Data Structures

- `struct st_nci_pipe_info` describes pipe metadata returned by the device-management gate.
- `st_nci_gates` lists mandatory HCI gates/pipes plus secure-element gates that are created externally.
- `struct st_nci_se_info` in `st-nci.h` stores ATR data, callbacks, timers, activation state, and secure-element presence status.
- Exported functions include `st_nci_hci_load_session`, `st_nci_hci_event_received`, `st_nci_hci_cmd_received`, `st_nci_discover_se`, `st_nci_enable_se`, `st_nci_disable_se`, `st_nci_se_io`, `st_nci_se_init`, and `st_nci_se_deinit`.

## Control Flow

Session load connects the device-management gate, asks for the pipe list, queries each pipe, and patches the NCI HCI gate/pipe tables for already-open pipes before opening link-management. Secure-element discovery creates an HCI network connection, initializes session data, optionally disables NFCEE in factory mode, configures an admin whitelist, and registers present UICC/eSE devices. Enabling or disabling a secure element sends an NFCEE mode-set command, waits for hot-plug or pipe-open completion, checks the host list, and for eSE reads ATR and sends a soft reset. APDU I/O starts a wait timer and sends transmit-data on the APDU reader gate; responses cancel the timer and call the stored callback. Connectivity events are translated into NFC secure-element connectivity or transaction notifications.

## Dependencies

The file depends on NFC NCI, NCI HCI helpers, timers, completions, sk_buffs, secure-element core APIs, and ST-NCI private state from `st-nci.h`.

## Integration Points

`core.c` installs these functions into `st_nci_ops`. NDLC/bus transports supply secure-element presence flags through probe. Vendor commands can set factory mode, which changes HCI network initialization and secure-element discovery behavior.

## Risks

Activation waits use completions triggered by hot-plug events or pipe-open commands; missing events can delay until timer completion and then produce ambiguous host-list results. EVT_TRANSACTION parsing is length-sensitive and must validate tags and lengths before allocation/copy. APDU timeout recovery alternates soft and hard reset behavior and calls the stored callback from timer context, so callback lifetime and locking are important.

## Test/Build Signals

Build signals include the secure-element callbacks resolving into `st_nci_ops`. Runtime signals include successful HCI session loading, whitelist programming, NFC secure-element registration, eSE ATR-derived wait timeout, APDU response callbacks, connectivity/transaction notifications, and timer cleanup during remove.
