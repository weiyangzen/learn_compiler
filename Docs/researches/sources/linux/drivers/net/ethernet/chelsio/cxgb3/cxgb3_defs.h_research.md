# Research: sources/linux/drivers/net/ethernet/chelsio/cxgb3/cxgb3_defs.h

## Purpose

`cxgb3_defs.h` provides small inline helpers for mapping T3 offload TID, STID, and ATID numbers to their in-memory table entries. It is used by offload receive/control paths to find connection state from hardware identifiers.

## Important APIs/data structures

The file includes `t3cdev.h` and `cxgb3_offload.h`, which define `struct tid_info`, `struct t3c_tid_entry`, `union active_open_entry`, and `union listen_entry`.

`atid2entry` maps an active-open TID into `tid_info.atid_tab`. `stid2entry` maps a server/listen TID into `tid_info.stid_tab`. `lookup_tid` validates a normal TID against `ntids` and returns the entry only if it has a client. `lookup_stid` validates range and filters out free-list entries. `lookup_atid` does the same for active-open TIDs.

## Control flow

The control flow is simple inline lookup logic. Range checks reject IDs outside their configured base/count. Normal TID lookup also checks whether the table entry has a client. STID and ATID lookup inspect the union `next` pointer and treat values inside the allocated TID/ATID table span as free-list links rather than active entries.

## Dependencies

The header depends on Linux SKB and TCP headers, `t3cdev.h`, and `cxgb3_offload.h`. It defines `VALIDATE_TID` as `1`, indicating lookup validation should be active in dependent code.

## Integration points

Offload connection handling uses these helpers to translate hardware response identifiers into software state. They integrate with T3 client registration, active open/listen table allocation, and receive/completion processing.

## Risks

The free-list detection relies on pointer range comparisons across the table allocation layout. If table allocation changes, these checks can become invalid. Incorrect base/count values in `tid_info` would cause wrong entry selection or NULL returns. Because the helpers are inline, behavioral changes propagate into every including object at compile time.

## Test/build signals

Build signals include successful compilation of offload code using `struct tid_info` and the union table types. Runtime signals include correct lookup of established, listening, and active-open connections, rejection of invalid TIDs, no NULL dereferences in response handling, and no stale free-list entries being treated as live clients.
