# Research: sources/linux/drivers/scsi/fnic/vnic_intr.h

## Purpose
This header defines the vNIC interrupt-control register ABI, interrupt object, and inline helpers for masking, unmasking, reading credits, and returning credits.

## Important APIs/Data Structures
`struct vnic_intr_ctrl` mirrors the interrupt MMIO block, including coalescing, mask, credit, and credit-return registers. `struct vnic_intr` stores index, owning `vnic_dev`, and MMIO control pointer. Inline helpers include `vnic_intr_unmask()`, `vnic_intr_mask()`, `vnic_intr_return_credits()`, `vnic_intr_credits()`, `vnic_intr_return_all_credits()`, and `vnic_intr_legacy_pba()`.

## Control Flow
Completion handling typically reads credits, services queues, then writes a packed credit-return value containing credit count plus optional unmask and timer-reset bits.

## Dependencies
The header depends on `vnic_dev.h`, Linux PCI/MMIO types, and the lifecycle functions in `vnic_intr.c`. Symbol aliases prevent built-in ENIC/FNIC name collisions.

## Integration Points
This file is used by FNIC interrupt setup and CQ service paths that need to acknowledge work to the device.

## Risks
Credit return packing uses fixed bit shifts. Incorrect unmask/reset flags can cause interrupt storms or suppressed interrupts.

## Test/Build Signals
Build validation covers register offsets and inline uses. Runtime signals are interrupt moderation, no lingering masked vectors, and stable legacy PBA reads where applicable.
