# Research: sources/linux/drivers/scsi/snic/vnic_intr.h

## Purpose
This header defines the Cisco snic vNIC interrupt-control register layout and the small inline operations used by the driver to mask, unmask, and return interrupt credits. It is the local hardware-facing contract for interrupt moderation and acknowledgement.

## Important APIs/data structures
`struct vnic_intr_ctrl` mirrors the interrupt-control MMIO block, including coalescing timer/value/type, mask-on-assertion, mask state, current credits, and the credit-return register. `struct vnic_intr` binds an interrupt index to its owning `struct vnic_dev` and mapped `struct vnic_intr_ctrl __iomem *`.

The important inline APIs are `svnic_intr_mask()`, `svnic_intr_unmask()`, `svnic_intr_return_credits()`, `svnic_intr_credits()`, and `svnic_intr_return_all_credits()`. External functions declared here are `svnic_intr_alloc()`, `svnic_intr_free()`, `svnic_intr_init()`, and `svnic_intr_clean()`.

## Control flow
The header itself contains no allocation logic, but it defines the interrupt fast path: handlers can read outstanding credits with `svnic_intr_credits()`, compose a credit-return value in `svnic_intr_return_credits()`, and optionally unmask or reset the moderation timer in the same MMIO write. Mask and unmask are single writes to `ctrl->mask`.

`svnic_intr_return_all_credits()` reads the current credit counter, then returns every credit while requesting both unmask and timer reset. Initialization and cleanup are delegated to the C implementation declared by the prototypes.

## Dependencies
The header depends on Linux PCI and I/O accessor definitions through `<linux/pci.h>` and on the snic vNIC device abstraction from `vnic_dev.h`. It assumes the caller already mapped the vNIC interrupt resource and that the `ctrl` pointer addresses device registers with the exact field offsets represented by `struct vnic_intr_ctrl`.

## Integration points
The interrupt object is part of the snic vNIC resource model. Other snic code is expected to allocate interrupt resources from a `struct vnic_dev`, configure coalescing through `svnic_intr_init()`, mask interrupts during teardown or polling transitions, and return credits from completion/interrupt service paths.

## Risks
Credit return packs control bits into the same value as the low 16-bit credit count; callers must not pass credit counts that depend on high bits. MMIO ordering and register layout are hardware contracts, so structure padding or field order changes would break device interaction. Incorrect masking or credit return can leave interrupts disabled, generate storms, or delay completions.

## Test/build signals
Build coverage should compile snic with this header included by interrupt and completion code, catching missing `vnic_dev` or I/O accessor declarations. Runtime signals include interrupts being maskable/unmaskable, credits returning without stalls, coalescing timer behavior matching configuration, and no interrupt timeouts during queue traffic or teardown.
