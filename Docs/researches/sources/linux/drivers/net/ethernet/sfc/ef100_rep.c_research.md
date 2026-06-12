# Research: sources/linux/drivers/net/ethernet/sfc/ef100_rep.c

## Purpose
`ef100_rep.c` implements EF100 VF representor netdevices. Representors expose VF-facing ports as Linux netdevices, route TX through the parent EF100 PF datapath with representor context, receive packets through a pseudo RX queue and NAPI, integrate with MAE/TC default rules, and expose representor-specific netdev, ethtool, stats, and devlink behavior.

## Important APIs and Data Structures
- `struct efx_rep` is defined in `ef100_rep.h` and is the private data for each representor netdevice.
- `efx_ef100_rep_netdev_ops` provides open, stop, start_xmit, parent ID, physical port name, stats, and TC setup operations.
- `efx_ef100_vfrep_create()` creates, configures, devlink-registers, and netdev-registers one VF representor.
- `efx_ef100_vfrep_destroy()` and `efx_ef100_fini_vfreps()` tear representors down.
- `efx_ef100_init_reps()` enumerates MAE m-ports and `efx_ef100_fini_reps()` destroys the MAE m-port hash table.
- `efx_ef100_rep_rx_packet()` copies a parent RX buffer into an SKB queued to the representor's pseudo RX list.
- `efx_ef100_find_rep_by_mport()` finds a representor by m-port label while protected by the representor list lock and caller-held RCU read lock.

## Control Flow
Representor creation allocates an Ethernet netdevice, initializes private fields and list state, links the representor into `efx->vf_reps` under lock, mirrors parent carrier/queue state if the parent is up, assigns netdev/ethtool operations, looks up the VF m-port, configures the TC default rule, creates the devlink port, and registers the netdevice.

Representor TX increments attempted-TX counters, takes the parent netdev TX lock, and calls `__ef100_hard_start_xmit()` with the representor pointer so EF100 TX can apply representor-specific context. Representor RX enforces a pseudo-ring depth using write/read indices, allocates a new SKB, copies packet bytes from the parent RX buffer, sets protocol metadata, updates stats, queues the SKB on `rx_list`, and schedules NAPI if the queue was previously primed. NAPI poll drains up to the budget into a local list, calls `netif_receive_skb_list()`, completes NAPI when under budget, and reschedules if new packets arrived during completion.

Destroy unregisters the representor netdevice, removes devlink state, deconfigures the default TC rule, unlinks from the parent list, synchronizes RCU, and frees the netdevice.

## Dependencies
This file includes `ef100_rep.h`, `ef100_netdev.h`, `ef100_nic.h`, `mae.h`, `rx_common.h`, `tc_bindings.h`, and `efx_devlink.h`. It depends on parent EF100 netdev transmit support, MAE m-port lookup/enumeration, TC flower/block/default-rule helpers, devlink port helpers, and RX buffer accessors.

## Integration Points
`ef100_nic.c` calls `efx_ef100_init_reps()` after successful MAE initialization and `efx_ef100_fini_reps()` during remove. SR-IOV/MAE code can call `efx_ef100_vfrep_create()` and `efx_ef100_vfrep_destroy()` as VFs appear/disappear. Parent netdev open/stop attaches or detaches representors. RX paths can locate representors by m-port and deliver packets through `efx_ef100_rep_rx_packet()`. TC setup operations pass representor context into shared TC code.

## Risks
- The pseudo RX queue uses unsigned write/read indices and a configurable ring size; incorrect wrap assumptions or too-large ring settings can affect drop behavior.
- RX copies packets with GFP_ATOMIC allocation pressure; sustained traffic can drop if NAPI does not drain fast enough.
- List lifetime relies on spinlock plus RCU synchronization; callers of `efx_ef100_find_rep_by_mport()` must honor the documented RCU requirement.
- TX statistics count attempted TX, while actual parent TX drops are accounted elsewhere, so representor stats can differ from hardware success.
- TC/default-rule failures abort representor creation, and MAE enumeration failure can leave representors unavailable while the parent netdevice still functions.

## Test and Build Signals
Build coverage requires TC/MAE/devlink symbols and the shared EF100 transmit helper signature. Runtime checks include creating and destroying VF representors, expected physical port names like `p<port>pf<pf>vf<vf>`, ethtool ring parameter get/set for pseudo RX size, TC flower/block offload on representors, TX through parent queues, RX delivery via NAPI, pseudo-ring drop counters, devlink port registration, and clean teardown under parent close/remove.
