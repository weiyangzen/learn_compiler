# Research: sources/linux/drivers/net/ethernet/marvell/octeontx2/nic/rep.h

## Purpose
`rep.h` defines the RVU representor driver interface, representor PCI ID, representor limits, stats, per-representor state, and exported lifecycle/event functions.

## Important APIs/Data Structures
The key structures are `rep_stats` and `rep_dev`. The header defines `PCI_DEVID_RVU_REP`, `RVU_MAX_REP`, the `RVU_REP_VF_INITIALIZED` flag, the `otx2_rep_dev()` helper, and prototypes for `rvu_rep_create()`, `rvu_rep_destroy()`, and `rvu_event_up_notify()`.

## Control Flow
The header has no executable flow beyond the inline PCI device helper. It establishes the state and API boundaries used by representor creation, destruction, and PF/VF event notification.

## Dependencies
It depends on Linux PCI headers and OcteonTX2 register, TX/RX, and common NIC headers. `rep_dev` embeds devlink, netdev, delayed work, flow config, and parent NIC references.

## Integration Points
`rep.c` implements the exported functions and owns `rep_dev` instances. Other OcteonTX2 code can use `otx2_rep_dev()` to recognize representor PCI devices and `rvu_event_up_notify()` to dispatch mailbox events into representor state.

## Risks
`RVU_MAX_REP` is tied to `OTX2_MAX_CQ_CNT`, so representor count and CQ allocation assumptions must remain aligned. `rep_dev` contains both control-plane and datapath state, so lifecycle ordering around delayed stats work, devlink port state, and flow configuration is important.

## Test/Build Signals
Build signals are successful inclusion by representor and common NIC code. Runtime signals include correct representor PCI matching, initialized-state flag updates, and representor lifecycle calls succeeding.
