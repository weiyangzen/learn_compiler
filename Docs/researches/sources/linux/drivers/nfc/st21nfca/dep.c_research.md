# Research: sources/linux/drivers/nfc/st21nfca/dep.c

## Purpose

This file implements NFC-DEP/P2P protocol handling for ST21NFCA HCI devices in both target mode and initiator mode. It builds and parses ATR, PSL, and DEP frames over HCI card-F/reader-F exchanges.

## Important APIs/Data Structures

- Packed structs describe ATR_REQ/RES, PSL_REQ/RES, and DEP request/response frame layouts.
- `struct st21nfca_dep_info` in the shared header stores current PNI, target index, timeout, bitrate/lr fields, pending TX skb, and TX work.
- Exported functions include `st21nfca_dep_event_received`, `st21nfca_tm_send_dep_res`, `st21nfca_im_send_atr_req`, `st21nfca_im_send_dep_req`, `st21nfca_dep_init`, and `st21nfca_dep_deinit`.
- Async callbacks handle ATR and DEP responses received through HCI command completion.

## Control Flow

Target-mode card-F events enter `st21nfca_dep_event_received`; send-data events are decoded as ATR_REQ, PSL_REQ, or DEP_REQ. ATR_REQ triggers ATR_RES generation and reports target-mode activation to the NFC core. PSL_REQ sends PSL_RES and adjusts card bitrate. DEP_REQ updates PNI, strips protocol header, and passes payload to `nfc_tm_data_received`. Initiator mode sends ATR_REQ using local or random NFCID3, then its callback stores remote general bytes, computes timeout, reports link-up, and optionally sends PSL_REQ. DEP_REQ sends prepend length/cmd/PFB fields and waits for an async response callback that handles I-PDU, ACK/NACK, or supervisor PDU cases. A work item serializes delayed reader-F sends through `nfc_hci_send_cmd_async`.

## Dependencies

The file depends on NFC HCI APIs, NFC DEP core helpers, random bytes, sk_buff manipulation, workqueues, and shared ST21NFCA state from `st21nfca.h`.

## Integration Points

`core.c` routes card-F events to `st21nfca_dep_event_received`, calls initiator DEP link-up/down helpers, and delegates target-mode sends. The NFC core receives activation and data callbacks through `nfc_tm_activated`, `nfc_dep_link_is_up`, and `nfc_tm_data_received`.

## Risks

Protocol parsing is length-sensitive and often mutates skb headers in place. PNI tracking must remain synchronized between target and initiator paths. Async callbacks sometimes return without freeing malformed skbs, so ownership review is important for error paths. The duplicated macro definition for timeout-bit checking is harmless but signals copy/paste fragility.

## Test/Build Signals

Build signals include exported DEP symbols resolving in the shared HCI object. Runtime signals include ATR_REQ/RES exchange, PSL bitrate change, DEP data delivery in both directions, link-up notification, and `cancel_work_sync` completing cleanly during deinit.
