# Research: sources/linux/drivers/net/wireless/marvell/mwifiex/wmm.h

## Purpose

This header exposes the mwifiex WMM scheduling interface and small inline helpers used by the rest of the driver. It defines WMM IE bit masks, declares priority mapping tables, and provides function prototypes for queue setup, enqueue/dequeue, RA-list management, AC downgrade, and firmware WMM status processing.

## Important APIs and Data Structures

- `enum ieee_types_wmm_aciaifsn_bitmasks` defines masks for AIFSN, ACM, and ACI fields in WMM AC parameters.
- `enum ieee_types_wmm_ecw_bitmasks` defines masks for ECW min and max fields.
- `mwifiex_get_tid()` reads the priority from the first SKB in an RA-list queue.
- `mwifiex_wmm_is_ra_list_empty()` scans all RA-list nodes under a TID list and reports whether every SKB queue is empty.
- Prototypes include TX enqueue/process APIs, RA-list lookup/update APIs, WMM init and association/status handlers, AC downgrade helpers, and TDLS channel-switch pause helpers.

## Control Flow

The header does not own runtime control flow, but it defines the callable surface that connects WMM internals to association, command response, data TX, TDLS, BA aggregation, and cleanup code. Inline helpers are intentionally simple and rely on callers to hold the appropriate queue/list locks when concurrent mutation is possible.

## Dependencies

The declarations depend on mwifiex core types such as `struct mwifiex_private`, `struct mwifiex_adapter`, `struct mwifiex_ra_list_tbl`, `struct ieee_types_wmm_parameter`, and `struct host_cmd_ds_command`, which are supplied by surrounding mwifiex headers. It also relies on kernel list and SKB queue helpers.

## Integration Points

- TX producers call `mwifiex_wmm_add_buf_txqueue()` or `mwifiex_wmm_add_buf_bypass_txqueue()`.
- TX workers call `mwifiex_wmm_process_tx()` and `mwifiex_process_bypass_tx()`.
- Association and firmware command code call WMM IE/status helpers.
- TDLS and station-management code call RA-list pause and lookup helpers.
- 11n/aggregation code can retrieve RA-list TIDs and validate RA-list nodes.

## Risks

- `mwifiex_get_tid()` returns `0` for an empty RA list, so callers must distinguish empty-list conditions when zero is meaningful.
- `mwifiex_wmm_is_ra_list_empty()` only checks SKB queues; list mutation safety is delegated to callers.
- The header exposes internal RA-list pointers, so stale-pointer bugs are possible if callers do not validate with `mwifiex_is_ralist_valid()` after dropping locks.

## Test/Build Signals

Compilation validates that mwifiex WMM declarations match the definitions in `wmm.c` and the structures in core mwifiex headers. Runtime test signals come indirectly from data TX, association, WMM status, TDLS pause, and queue cleanup paths using these APIs.
