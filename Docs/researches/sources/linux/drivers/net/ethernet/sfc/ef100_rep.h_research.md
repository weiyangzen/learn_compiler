# Research: sources/linux/drivers/net/ethernet/sfc/ef100_rep.h

## Purpose
`ef100_rep.h` declares the EF100 representor private data structures and representor lifecycle/RX/m-port helper APIs used by EF100 NIC, netdev, RX, TC, and SR-IOV support.

## Important APIs and Data Structures
- `struct efx_rep_sw_stats` stores representor software counters as atomics for RX/TX packets, bytes, drops, and TX errors.
- `struct efx_rep` stores the parent PF, representor netdevice, logging mask, m-port ID, VF index, pseudo RX queue indices and size, default TC rule, parent list node, RX SKB list/lock, NAPI object, stats, and devlink port pointer.
- `efx_ef100_vfrep_create()`, `efx_ef100_vfrep_destroy()`, and `efx_ef100_fini_vfreps()` manage VF representor lifetime.
- `efx_ef100_rep_rx_packet()` injects packets into a representor RX path.
- `efx_ef100_find_rep_by_mport()` finds a representor for a VF m-port label and documents its RCU requirement.
- `efx_ef100_init_reps()` and `efx_ef100_fini_reps()` manage representor/MAE m-port enumeration state.
- `ef100_mport_on_local_intf()` and `ef100_mport_is_vf()` classify MAE m-port descriptors.

## Control Flow
The header defines shared state for representor control flow. Creation fills `struct efx_rep`, adds it to the parent list, configures TC/devlink/netdev state, and registration exposes it to the kernel. RX paths call `efx_ef100_find_rep_by_mport()` and then `efx_ef100_rep_rx_packet()`. Teardown removes representors from the parent list and frees associated netdevices and MAE m-port state.

## Dependencies
It includes `net_driver.h` and `tc.h`, and forward-declares `struct devlink_port` and `struct mae_mport_desc`. It depends on common SFC netdev/NAPI/list/stat types, TC flow-rule state, and MAE descriptor semantics.

## Integration Points
`ef100_rep.c` defines the declared functions and netdev ops. `ef100_netdev.h` includes this header so the shared EF100 TX function can accept a representor pointer. `ef100_nic.c` uses init/fini representor APIs during PF MAE setup and removal. Other EF100 RX/TC/SR-IOV code can use the m-port and representor lookup helpers.

## Risks
- `struct efx_rep` is shared mutable state; changes affect netdev ops, NAPI RX, TC default rules, devlink, and list lifetime.
- The API distinguishes m-port labels from m-port IDs in `efx_ef100_find_rep_by_mport()`; mixing them can route traffic to the wrong representor or fail lookup.
- Atomic stats avoid locking overhead but can obscure ordering relative to SKB queue operations.

## Test and Build Signals
Build should confirm representor declarations match `ef100_rep.c` and users in EF100 netdev/NIC/RX/TC code. Runtime signals include successful representor list lookup under RCU, correct m-port classification, stable stats, NAPI RX delivery, and complete cleanup of devlink/netdev/TC state.
