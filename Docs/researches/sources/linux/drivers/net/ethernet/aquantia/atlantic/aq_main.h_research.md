# Research: sources/linux/drivers/net/ethernet/aquantia/atlantic/aq_main.h

## Purpose
Declares the small public netdev-front-end API exported by `aq_main.c` to other Atlantic modules.

## Important APIs/Data Structures
Declares `aq_ndev_schedule_work(struct work_struct *work)`, `aq_ndev_alloc(void)`, `aq_ndev_open(struct net_device *ndev)`, and `aq_ndev_close(struct net_device *ndev)`. It includes `aq_common.h` for shared driver definitions and forward-compatible kernel types.

## Control Flow
No executable control flow. The declared functions allow PCI/NIC code and ethtool setters to allocate, open, close, or schedule netdev work without depending on static internals of `aq_main.c`.

## Dependencies
Depends on Linux `net_device` and workqueue types through included headers. The implementation depends on the Atlantic NIC core, filters, PTP, and PCI layers.

## Integration Points
`aq_pci_func` and other setup code can call `aq_ndev_alloc`; ethtool ring/private-flag changes can call close/open helpers; service code can enqueue work through `aq_ndev_schedule_work`.

## Risks
Open/close helpers perform real hardware lifecycle transitions, so callers must respect netdev running state and locking expectations. The schedule helper assumes `aq_ndev_wq` has been created by module init.

## Test/Build Signals
Compilation validates external calls. Runtime validation includes successful netdev allocation during PCI probe, ethtool-triggered restarts, and scheduled work execution before module exit destroys the workqueue.
