# Research: sources/linux/drivers/nfc/st21nfca/se.c

## Purpose

This file implements secure-element support for ST21NFCA HCI devices. It discovers UICC/eSE availability, controls activation and deactivation, handles APDU reader and connectivity events, and manages APDU wait-time recovery.

## Important APIs/Data Structures

- Event constants cover UICC/eSE activation, reset, APDU transmit, WTX, connectivity, and transaction events.
- `struct st21nfca_se_info` in the shared header holds ATR, callbacks, timers, timeout work, pipe counts, activation state, and error state.
- Exported functions include SE discovery, enable/disable, APDU I/O, connectivity/APDU event handling, and init/deinit.
- BWI/ATR helper functions derive APDU wait timeout from the eSE ATR.

## Control Flow

Discovery reports configured UICC and eSE devices unless factory mode is set. Enable/disable sends device-management HCI events for the selected secure element, waits for hot-plug/pipe completion through a completion and activation timer, then checks the admin host list to confirm state. eSE enable also reads ATR and sends a soft reset. APDU I/O stores the callback, starts the BWI timer, and sends transmit-data on the APDU reader gate. APDU response events cancel the timer/work, send end-of-transfer, and invoke the callback. WTX events extend the timer. Timeout work alternates between soft reset and hard reset recovery, then calls back with `-ETIME`. Connectivity events report NFC SE connectivity or parse EVT_TRANSACTION TLV payloads into `nfc_evt_transaction`.

## Dependencies

The file depends on NFC HCI helpers, NFC secure-element APIs, timers, workqueues, completions, sk_buffs, and shared ST21NFCA private state.

## Integration Points

`core.c` installs these callbacks in `st21nfca_hci_ops` and routes APDU/connectivity events here. Vendor factory mode in `vendor_cmds.c` suppresses discovery. Device properties from the I2C transport determine which secure elements are registered.

## Risks

`st21nfca_hci_control_se` reads `sk_host_list->data[i]` after scanning and assumes a usable entry; absent host IDs can be risky. APDU callback lifetime crosses timer/work and event contexts. Transaction event parsing must remain strict because malformed AID/parameter lengths would otherwise corrupt the allocated notification.

## Test/Build Signals

Build signals include exported SE symbols resolving into the HCI core. Runtime signals include SE registration from presence flags, successful activation/deactivation, ATR-based timeout updates, APDU callback success and timeout recovery, WTX timer extension, and connectivity/transaction notifications.
