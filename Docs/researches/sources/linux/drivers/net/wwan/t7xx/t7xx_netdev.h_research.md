# Research: sources/linux/drivers/net/wwan/t7xx/t7xx_netdev.h

## Purpose
This header defines the CCMNI netdev controller and per-interface structures used by the t7xx WWAN data path.

## Important APIs/data structures
Constants define queue counts, maximum/default NIC devices, watchdog timeout, MTU limit, and NAPI budget. `struct t7xx_ccmni` stores an interface index, open usage count, netdev pointer, and controller pointer. `struct t7xx_ccmni_ctrl` stores the PCI device, DPMAIF controller, CCMNI instance array, DPMAIF callbacks, modem state notifier, WWAN registration flag, dummy NAPI netdev, NAPI pointers, and NAPI reference state. Exported APIs are `t7xx_ccmni_init` and `t7xx_ccmni_exit`.

## Control flow
The header describes state used by `t7xx_netdev.c`: init allocates and wires the controller, FSM events update `md_sta`, open/close update usage and NAPI refcounts, and DPMAIF callbacks use the controller for RX/TX notifications.

## Dependencies
It depends on Linux netdevice/types, DPMAIF shared types, PCI device state, and FSM notifier definitions.

## Integration points
`struct t7xx_pci_dev` holds a `ccmni_ctlb` pointer. DPMAIF data-path initialization receives callbacks from this controller, while the WWAN core creates netdevs backed by `struct t7xx_ccmni`.

## Risks
`NIC_DEV_MAX` bounds runtime netdev indices; out-of-range link IDs must be rejected. The controller stores shared NAPI pointers for multiple netdevs, so refcounting must stay correct across open/close and modem state changes.

## Test/build signals
Compilation validates cross-file structure usage. Runtime signals include netdev creation/removal, NAPI enable/disable reference behavior, and DPMAIF callback delivery to the correct CCMNI instance.
