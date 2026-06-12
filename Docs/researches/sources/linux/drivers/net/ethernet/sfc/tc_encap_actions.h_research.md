# Research: sources/linux/drivers/net/ethernet/sfc/tc_encap_actions.h

## Purpose
This header defines the SFC TC encapsulation offload objects and public APIs. It models neighbour-bound tunnel header metadata used by flower action sets and provides notifier entry points for neighbour and netdevice changes.

## Important APIs/Data Structures
`struct efx_neigh_binder` stores network namespace, IPv4/IPv6 destination key, resolved hardware address, validity flag, TTL, dying flag, held egress device and namespace references, refcount, last-used time, users list, rhashtable linkage, work item, and owning NIC. `struct efx_tc_encap_action` stores encap type, tunnel key, destination mport, generated header length/data, neighbour pointer, user lists, rhashtable linkage, refcount, and firmware ID. `EFX_TC_MAX_ENCAP_HDR` caps generated headers at 126 bytes.

## Control Flow
The header does not implement the algorithms, but it establishes the flow: initialize rhashtables, create or reuse encap metadata from an `ip_tunnel_info`, check rule readiness by neighbour validity, release metadata by refcount, unregister egress devices on netdevice events, and process neighbour netevents.

## Dependencies
It includes `net_driver.h`, `<linux/refcount.h>`, and `<net/tc_act/tc_tunnel_key.h>` when SR-IOV is enabled. It depends on driver encap type definitions, Linux netdevice tracking types, and tunnel key structures.

## Integration Points
Flower parsing stores encap metadata on action sets, MAE firmware uses the generated header and `fw_id`, and neighbour/netdevice notifier paths keep the metadata synchronized with the host network stack.

## Risks
The structures carry live netdevice and net namespace references, so release ordering must match the implementation. Non-SRIOV builds only expose a stub `efx_tc_netevent_event()` and not the full API.

## Test/Build Signals
Build coverage should include SR-IOV and non-SRIOV variants plus IPv6-enabled and IPv6-disabled builds. Tests should verify that header length remains within `EFX_TC_MAX_ENCAP_HDR` for supported tunnel types.
