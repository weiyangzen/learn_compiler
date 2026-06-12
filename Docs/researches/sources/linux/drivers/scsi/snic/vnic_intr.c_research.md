# Research: sources/linux/drivers/scsi/snic/vnic_intr.c

## Purpose
This file implements minimal allocation, initialization, cleanup, and free helpers for vNIC interrupt-control resources.

## Important APIs/Data Structures
The public functions are `svnic_intr_alloc()`, `svnic_intr_init()`, `svnic_intr_clean()`, and `svnic_intr_free()`. They operate on `struct vnic_intr`, its MMIO `ctrl` block, and a `struct vnic_dev` resource provider.

## Control Flow
Allocation records index and vNIC device, then obtains the interrupt-control MMIO resource with `svnic_dev_get_res()`. Initialization writes coalescing timer, coalescing type, mask-on-assertion, and clears interrupt credits. Cleaning clears credits again. Freeing drops the control pointer.

## Dependencies
The file depends on `vnic_dev.h` and `vnic_intr.h` for resource lookup and control-register definitions, and on MMIO write helpers.

## Integration Points
`snic_res.c` allocates and initializes interrupt resources after MSI-X mode is selected. `snic_isr.c` returns credits through inline helpers in `vnic_intr.h` after servicing interrupts.

## Risks
The helper does not own PCI IRQ vectors; it only binds MMIO interrupt controls. Callers must coordinate with PCI vector allocation/free in `snic_isr.c`. Invalid resource indexes return `-EINVAL` during allocation.

## Test/Build Signals
Runtime signals include successful interrupt-control resource lookup, expected interrupt coalescing behavior, and correct credit clearing during queue cleanup/remove.
