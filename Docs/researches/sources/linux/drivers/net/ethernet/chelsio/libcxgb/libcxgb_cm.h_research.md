# Research: sources/linux/drivers/net/ethernet/chelsio/libcxgb/libcxgb_cm.h

## Purpose
This header declares and defines common Chelsio connection-management utilities. It covers tuple extraction, route lookup, negative-advice status checks, MTU/window helpers, and inline CPL work-request constructors.

## Important APIs/Data Structures
- Declarations for `cxgb_get_4tuple()`, `cxgb_find_route()`, and `cxgb_find_route6()`.
- `cxgb_is_neg_adv()` identifies retransmit, persist, and keepalive negative advice statuses.
- `cxgb_best_mtu()` and `cxgb_compute_wscale()` calculate aligned MTU and TCP window scale choices.
- Inline constructors build `CPL_TID_RELEASE`, `CPL_CLOSE_CON_REQ`, `CPL_ABORT_REQ`, `CPL_ABORT_RPL`, and `CPL_RX_DATA_ACK` skbs.

## Control Flow
The inline work-request helpers append zeroed CPL payloads to already allocated skbs, initialize TP WR headers, fill opcode/TID fields, set TX queue priority/channel, and attach ARP error handlers when needed.

## Dependencies
The header depends on Linux TCP headers and Chelsio `cxgb4`, `t4_msg`, and `l2t` definitions. Callers must allocate skbs with enough space before invoking CPL constructors.

## Integration Points
This header is intended for Chelsio offload consumers that need shared route/tuple helpers and common CPL construction without duplicating boilerplate.

## Risks
Inline constructors do not allocate or bounds-check skb space. Incorrect `len`, `tid`, or `chan` arguments produce malformed hardware requests. `cxgb_best_mtu()` assumes standard TCP/IP header sizing and optional timestamps only.

## Test/Build Signals
Build coverage should catch drift in CPL structure names or Chelsio macros. Runtime tests should validate emitted CPL opcodes, priorities, TIDs, and ARP error handling in close, abort, release, and RX credit flows.
