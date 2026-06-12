# Research: sources/linux/drivers/net/ethernet/pensando/ionic/ionic.h

## Purpose
`ionic.h` is the central private header for the Ionic Ethernet driver. It defines driver identity constants, supported PCI IDs, global timing constants, VF bookkeeping, the top-level `struct ionic`, and prototypes for cross-object driver operations.

## Important APIs/Data Structures
Key constants include `IONIC_DRV_NAME`, `IONIC_DRV_DESCRIPTION`, `PCI_VENDOR_ID_PENSANDO`, PF/VF PCI device IDs, `DEVCMD_TIMEOUT`, and PHC scaling constants. `struct ionic_vf` stores per-VF configuration shadow state and DMA-backed stats. `struct ionic` owns the PCI and device pointers, devlink port, `struct ionic_dev`, devcmd mutex, debugfs dentry, BAR descriptors, identity data, workqueue, primary LIF, queue/interrupt sizing, interrupt bitmap, affinity masks, doorbell workaround work, notifier, VF operation lock/state, and watchdog timer.

The prototypes cover admin queue posting/waiting, notify/admin completion service, devcmd wait/error printing, setup/identify/init/reset, port identify/init/reset, and doorbell workaround detection.

## Control Flow
This header has no runtime flow, but it defines the object graph followed by probe and runtime paths. `ionic_bus_pci.c` allocates `struct ionic` through devlink, fills PCI/device fields, and drives setup. `ionic_dev.c` initializes `ionic->idev`, watchdog, CMB, and doorbell work. `ionic_lif.c` consumes queue counts, interrupt state, and the LIF pointer. Devcmd and adminq helpers use the declared prototypes to sequence firmware operations.

## Dependencies
The header includes firmware ABI definitions from `ionic_if.h`, device abstractions from `ionic_dev.h`, and devlink declarations from `ionic_devlink.h`. It forward-declares `struct ionic_lif` to avoid circular inclusion.

## Integration Points
Almost every Ionic C file includes this header. PCI IDs are consumed by `ionic_bus_pci.c`; driver name is used by PCI registration, debugfs, and module identity; `struct ionic` is the shared state passed through bus, devlink, dev, LIF, ethtool, firmware, debugfs, and auxiliary-bus code.

## Risks
`struct ionic` is a shared ownership boundary; lifetime bugs can occur if fields such as `lif`, `wq`, `vfs`, BAR mappings, or devlink port are torn down out of order. VF locking expectations are embedded in `vf_op_lock`. Queue/interrupt sizing fields are filled by firmware-dependent code and later trusted by LIF allocation. Changing constants such as `DEVCMD_TIMEOUT` changes command wait behavior across the driver.

## Test/Build Signals
Build signals are successful inclusion across all Ionic objects without circular type failures. Runtime signals include correct PCI ID binding, devlink allocation using `sizeof(struct ionic)`, stable watchdog/workqueue setup, and clean VF/LIF teardown using the fields declared here.
