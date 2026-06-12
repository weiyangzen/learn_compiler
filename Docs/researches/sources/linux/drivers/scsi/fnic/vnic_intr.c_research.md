# Research: sources/linux/drivers/scsi/fnic/vnic_intr.c

## Purpose
This file implements lifecycle and initialization for vNIC interrupt-control resources.

## Important APIs/Data Structures
`vnic_intr_alloc()` binds `struct vnic_intr` to a `RES_TYPE_INTR_CTRL` MMIO resource. `vnic_intr_init()` programs coalescing timer, coalescing type, mask-on-assertion, and clears interrupt credits. `vnic_intr_clean()` clears credits during reset/cleanup. `vnic_intr_free()` drops the control pointer.

## Control Flow
Driver setup allocates an interrupt resource by index, initializes coalescing policy, and later uses inline helpers from `vnic_intr.h` to mask/unmask and return credits. Teardown cleans credits and clears the resource pointer.

## Dependencies
It depends on `vnic_dev_get_res()` and Linux MMIO accessors. Delay headers are included for consistency with related vNIC files but this file itself does not poll.

## Integration Points
FNIC queue and completion processing uses the interrupt object to coordinate interrupt coalescing and credit returns after CQ service.

## Risks
Failure to hook the MMIO resource returns `-EINVAL`; callers must handle partial device setup. Incorrect coalescing values can increase latency or interrupt pressure.

## Test/Build Signals
Build coverage verifies register field names. Runtime signals include successful interrupt allocation logs, correct interrupt rate/coalescing behavior, and no lost interrupts after cleanup.
