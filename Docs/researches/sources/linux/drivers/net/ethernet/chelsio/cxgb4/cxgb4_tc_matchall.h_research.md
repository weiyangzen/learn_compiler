# Research: sources/linux/drivers/net/ethernet/chelsio/cxgb4/cxgb4_tc_matchall.h

## Purpose
This header defines the per-port state and entry points for cxgb4 TC matchall offload. It separates egress policing state from ingress filter/mirror state.

## Important APIs/Data Structures
- `enum cxgb4_matchall_state` represents disabled versus enabled offload.
- `struct cxgb4_matchall_egress_entry` stores state, hardware traffic class, and TC cookie.
- `struct cxgb4_matchall_ingress_entry` stores state, filter TIDs/specifications for each filter type, mirror VI id, counters, and last-used timestamp.
- `struct cxgb4_tc_port_matchall` groups egress and ingress state for one port.
- `struct cxgb4_tc_matchall` owns the adapter-wide per-port array.
- Prototypes cover replace, destroy, stats, init, and cleanup.

## Control Flow
There is no executable flow in the header. The declared structures are allocated during adapter TC matchall initialization, indexed by `port_id`, populated during TC replace, and reset during destroy or adapter cleanup.

## Dependencies
The header includes `<net/pkt_cls.h>` for matchall offload types. It expects `CXGB4_FILTER_TYPE_MAX`, `struct ch_filter_specification`, `struct adapter`, and `struct net_device` from surrounding cxgb4 headers.

## Integration Points
`cxgb4_tc_matchall.c` owns the implementation. TC setup dispatchers call the declared replace/destroy/stats functions. Scheduler and filter code consume fields stored in the per-port state.

## Risks
The ingress arrays are sized by `CXGB4_FILTER_TYPE_MAX`; changes to filter type enumeration must remain compatible with the IPv4/IPv6 loop logic in the C file. The header exposes stored filter specs directly, so lifecycle ordering must ensure specs remain valid until deletion finishes.

## Test/Build Signals
Build validates the filter type and filter spec dependencies. Runtime signals are per-port independent matchall state, correct cookie matching, and cleanup freeing enabled ingress/egress offloads before deallocating the arrays.
