# Research: sources/linux/drivers/net/ethernet/sfc/tc_counters.h

## Purpose
This header defines SFC TC counter types, counter state, cookie-to-counter index state, and the public counter-management API used by flower, conntrack, and channel code.

## Important APIs/Data Structures
`enum efx_tc_counter_type` maps driver counter classes to MAE protocol counter types: action rule, conntrack, and outer rule. `struct efx_tc_counter` records firmware ID, type, rhashtable node, update lock, generation mark, current and previously reported packet/byte counts, last touched time, notification work, and action-set users. `struct efx_tc_counter_index` maps a TC cookie to a refcounted counter. The header declares init/fini functions, allocate/release helpers, index get/put/find helpers, and `efx_tc_channel_type`.

## Control Flow
The header establishes the object ownership model: callers obtain counters either directly or through a cookie index, update users under the counter lock, and release through the matching put/release path. The actual streaming receive flow is provided by the channel type declared here.

## Dependencies
It includes `<linux/refcount.h>`, `net_driver.h`, and `mcdi_pcol.h` for MAE counter protocol constants. It assumes driver definitions for `struct efx_nic`, `struct efx_channel_type`, and TC action-set users.

## Integration Points
Flower rules and conntrack entries use these counters for delayed hardware stats. The channel subsystem consumes `efx_tc_channel_type` to attach raw MAE counter RX processing to an interrupt vector.

## Risks
Counter fields are shared by RX update, stats reporting, and encap neighbour work. Callers must respect spinlock, RCU, refcount, and user-list ownership conventions to avoid stale counter references.

## Test/Build Signals
Build signals include correct MAE counter enum mapping and channel-type availability. Tests should verify that all counter types are accepted, cookie references reuse a single counter, and release paths flush work before freeing.
