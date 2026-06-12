# Research: sources/linux/drivers/net/ethernet/marvell/octeontx2/nic/rep.c

## Purpose
`rep.c` implements the RVU representor PCI driver and representor netdev lifecycle. It creates per-PF/VF representor interfaces, configures e-switch mode, handles representor NAPI/IRQ resources, forwards representor TX through parent SQs, reports stats, and bridges TC flower offload to representor MCAM state.

## Important APIs/Data Structures
External functions are `rvu_rep_create()`, `rvu_rep_destroy()`, and `rvu_event_up_notify()`. The driver defines `rvu_rep_driver`, `rvu_rep_netdev_ops`, representor TC callbacks, devlink port operations, NAPI initialization/free helpers, resource init/free helpers, and mailbox notification helpers. It operates on `struct rep_dev`, `struct rep_stats`, `struct otx2_nic`, and `struct otx2_flow_config`.

## Control Flow
PCI probe enables the device, maps resources through common init, marks representor mode, gets representor count, and registers devlink. `rvu_rep_create()` allocates queue resources, allocates representor netdevs, registers devlink ports and netdevs, initializes delayed stats work, sets up NAPI and CQ interrupts, and enables e-switch mode. TX validates length and appends the SKB to the parent queue indexed by `rep_id`. Open/stop notify the PF/VF of port state. Destroy disables e-switch mode, tears down CQ/NAPI resources, unregisters representor netdevs and devlink ports, frees flow configs, and releases queue resources.

## Dependencies
The file depends on PCI, netdev, devlink, TC flow blocks, mailbox helpers, common OcteonTX2 resource management, `otx2_txrx.c` datapath functions, and `rep.h` structure definitions.

## Integration Points
Representor TC setup reuses `otx2_setup_tc_cls_flower()` by temporarily presenting representor-specific `netdev`, `flags`, `pcifunc`, and `flow_cfg` through the parent `otx2_nic`. MCAM entries are allocated with the representor `pcifunc`. NAPI reuses `otx2_napi_handler()`. PF/VF state, MTU, and port-state changes are delivered through `rep_event_notify` mailbox messages.

## Risks
Representor code mutates parent `otx2_nic` fields while setting up TC offloads, which is sensitive to concurrency with other parent operations. Error paths in `rvu_rep_create()` must unregister only initialized representors. Stats are delayed-work based and depend on VF initialized state. The NAPI setup assumes enough representors for CINT queues and maps each CINT to a representor netdev.

## Test/Build Signals
Build signals include representor PCI ID support and common NIC symbols. Runtime signals include successful representor probe, devlink port registration, representor netdev creation, e-switch enable/disable, TX/RX over representors, VF state notifications, TC flower offload on representor devices, and clean remove without NAPI/IRQ warnings.
