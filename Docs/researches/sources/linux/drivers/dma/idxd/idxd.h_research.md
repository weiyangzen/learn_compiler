# Research: sources/linux/drivers/dma/idxd/idxd.h

## Purpose
This header is the central internal contract for the Intel IDXD subsystem. It defines all core device/workqueue/group/engine/cdev/descriptor structures, type enums, inline policy helpers, portal addressing rules, subdriver registration macros, and cross-file function prototypes.

## Important APIs/data structures
- Core identity types: `enum idxd_dev_type`, `enum idxd_type`, `struct idxd_dev`, `struct idxd_device_driver`.
- Interrupt and topology structures: `struct idxd_irq_entry`, `struct idxd_group`, `struct idxd_engine`, `struct idxd_wq`, `struct idxd_device`.
- DMA-facing structures: `struct idxd_dma_dev`, `struct idxd_dma_chan`, `struct idxd_desc`, `enum idxd_complete_type`, `enum idxd_completion_status`.
- User/cdev-facing structure: `struct idxd_cdev`.
- EVL/fault handling structures: `struct idxd_evl`, `struct idxd_evl_fault`.
- Saved-state structure for FLR recovery: `struct idxd_saved_states`.
- Inline helpers for:
  - config-device conversions (`confdev_to_*`)
  - type tests (`is_dsa_dev`, `is_idxd_wq_user`, etc.)
  - WQ mode/PASID support (`wq_dedicated`, `wq_shared_supported`, `wq_pasid_enabled`)
  - portal offset/address calculations (`idxd_get_wq_portal_full_offset`, `idxd_wq_portal_addr`)
  - trivial client refcounting (`idxd_wq_get`, `idxd_wq_put`)
  - IAA batch-size special cases
  - driver-name matching and subdriver registration (`idxd_driver_register`, `module_idxd_driver`)
- Prototype surface spanning bus/device/dma/cdev/debugfs/perfmon code.

## Control flow
- The header itself is declarative, but it defines the major control seams:
  - `idxd_device_driver` probe/remove/desc-complete callbacks are the bus-level polymorphic interface.
  - `idxd_desc_complete()` routes descriptor completion to the currently bound WQ driver.
  - Portal helpers implement the per-submission MMIO address rotation used by user and kernel submission paths.
  - Inline capability helpers determine whether shared WQs, PASID, SGL, or batch features are legal at runtime.

## Dependencies
- Linux DMAEngine, PCI, IOMMU, perf, crypto, cdev, waitqueue, bitmap, and sbitmap infrastructure.
- UAPI definitions from `<uapi/linux/idxd.h>` plus hardware-register unions/macros from `registers.h`.

## Integration points
- Included by every researched IDXD implementation file in this set.
- Bridges the bus core [bus.c](/home/sansha-2/Github/learn_compiler/sources/linux/drivers/dma/idxd/bus.c), probe/init layer [init.c](/home/sansha-2/Github/learn_compiler/sources/linux/drivers/dma/idxd/init.c), device control [device.c](/home/sansha-2/Github/learn_compiler/sources/linux/drivers/dma/idxd/device.c), DMAEngine binding [dma.c](/home/sansha-2/Github/learn_compiler/sources/linux/drivers/dma/idxd/dma.c), userspace cdev layer [cdev.c](/home/sansha-2/Github/learn_compiler/sources/linux/drivers/dma/idxd/cdev.c), and compatibility/debugfs/defaults helpers.
- Export macros and prototypes expose the namespace boundary to omitted companion files like `irq.c`, `submit.c`, and `sysfs.c`.

## Risks
- This header is large and high-coupling; small field changes ripple through many C files.
- `client_count` helpers are simple integer increments/decrements, so thread-safety depends on external locking discipline.
- Portal offset logic intentionally tolerates occasional reuse for speed; that assumption is performance-driven and hardware-specific.
- Some policy helpers encode hardware-family assumptions, especially the IAA no-batch special case and SGL availability checks.

## Test/build signals
- Because every IDXD implementation unit includes this header, clean compilation across the driver is the main signal.
- Namespace helpers and exported prototypes are also a modpost/link-time signal that cross-object contracts remain consistent.
