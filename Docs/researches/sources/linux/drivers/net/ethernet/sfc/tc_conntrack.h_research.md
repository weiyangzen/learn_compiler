# Research: sources/linux/drivers/net/ethernet/sfc/tc_conntrack.h

## Purpose
This header defines the SFC TC conntrack offload data model and lifecycle API. It is gated by `CONFIG_SFC_SRIOV`, matching the driver feature set that uses MAE TC offload.

## Important APIs/Data Structures
`struct efx_tc_ct_zone` stores a 16-bit zone key, rhashtable linkage, refcount, associated `nf_flowtable`, owning `efx_nic`, a mutex, and the list of CT entries in that zone. `struct efx_tc_ct_entry` stores the offload cookie, L2/L3/L4 tuple, NAT direction and translated IP/port, zone pointer, CT mark, counter pointer, and zone-list node. Public declarations cover init, destroy, fini, zone register, and zone unregister.

## Control Flow
The header defines no direct logic. Consumers initialize conntrack rhashtables, register zones when flowtable offload is needed, receive TC flow callbacks through the registered zone, and unregister zones when no longer referenced.

## Dependencies
It includes `net_driver.h`, `<linux/refcount.h>`, and `<net/netfilter/nf_flow_table.h>` in SR-IOV builds. It forward-depends on `struct efx_tc_counter` from the counter subsystem without including that header directly.

## Integration Points
The structures are shared between conntrack parsing, MAE firmware insertion/removal, and counter reporting. `nf_flowtable` linkage makes the zone object the bridge between netfilter flow offload callbacks and driver hardware state.

## Risks
Non-SRIOV builds see none of these structures or function declarations, so call sites must be configuration-aware. The `efx_tc_ct_entry` rhashtable key length depends on fields before `linkage`, so changing structure layout before that member changes lookup semantics.

## Test/Build Signals
Build coverage should include SR-IOV enabled and disabled variants. Structure-layout changes should be checked with tests that insert, find, and remove CT entries by cookie and tuple-derived key material.
