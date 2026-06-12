# Research: sources/linux/drivers/mailbox/arm_mhu_db.c

## Purpose
`arm_mhu_db.c` implements the ARM MHU doorbell mailbox variant. It lets clients allocate individual doorbell bits within the three physical MHU channels via two-cell device-tree mailbox specifiers.

## Important APIs/Data Structures
`struct mhu_db_link` stores per-physical-channel IRQ and MMIO bases. `struct arm_mhu` owns the controller and device. `struct mhu_db_channel` records the parent controller, physical channel number, and doorbell bit. Important helpers include `mhu_db_mbox_xlate()`, `mhu_db_mbox_irq_to_channel()`, and `mhu_db_mbox_clear_irq()`.

## Control Flow
Probe requires compatible `arm,mhu-doorbell` and `#mbox-cells = <2>`, maps resources, allocates a bounded channel array, registers the mailbox controller with a custom `of_xlate`, and requests physical-channel IRQs. `of_xlate` validates `(pchan, doorbell)`, rejects duplicates, finds a free slot, and allocates channel private data. Sending sets one bit in TX `INTR_SET`; receiving loops over active bits, reports the matching channel, and clears each bit.

## Dependencies
The driver depends on AMBA resources, OF mailbox specifiers, devm IRQ allocation, MMIO accessors, and the mailbox controller framework.

## Integration Points
Clients reference the controller with two cells: physical channel and doorbell number. Kbuild includes this file under `CONFIG_ARM_MHU` with the base MHU driver. It registers as AMBA driver name `mhu-doorbell`.

## Risks
The dynamic `of_xlate` allocation limits active logical channels to `MHU_CHAN_MAX` (20), not all possible 96 doorbells. Shutdown frees `con_priv` with `devm_kfree()`, which is unusual because devm allocations are also released on device teardown. The IRQ handler always returns `IRQ_HANDLED`, even if no mapped channel is found after pchan decode.

## Test/Build Signals
Build needs AMBA, OF, and mailbox support. Runtime signals include correct parsing of `#mbox-cells`, duplicate channel requests returning `-EBUSY`, invalid pchan/doorbell returning `-EINVAL`, and receive IRQs delivering callbacks for each active doorbell bit.
