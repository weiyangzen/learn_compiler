# Research: sources/linux/drivers/scsi/fdomain.c

## Purpose

`fdomain.c` is the shared low-level SCSI driver core for Future Domain TMC-16x0 ISA and TMC-3260 PCI host adapters. It identifies supported chips, resets the hardware, manages SCSI bus arbitration/selection, transfers PIO data through the adapter FIFO, handles interrupts through deferred work, implements SCSI host template callbacks, and exports create/destroy routines used by the ISA and PCI front ends.

## Important APIs/Data Structures

- Hardware constants `FIFO_COUNT` and `PARITY_MASK` tune FIFO interrupt threshold and parity control.
- `enum chip_type` distinguishes unknown, TMC-1800, TMC-18C50, and TMC-18C30 chips.
- `struct fdomain` is per-host private state: I/O base, current command, chip type, and work item.
- `fdomain_scsi_pointer()` returns per-command private `struct scsi_pointer` storage used for phase, command byte index, data direction, status, and message.
- Key internal routines include `fdomain_identify()`, `fdomain_test_loopback()`, `fdomain_reset()`, `fdomain_select()`, `fdomain_finish_cmd()`, `fdomain_read_data()`, `fdomain_write_data()`, `fdomain_work()`, and `fdomain_irq()`.
- SCSI callbacks are `fdomain_queue()`, `fdomain_abort()`, `fdomain_host_reset()`, and `fdomain_biosparam()`.
- Exported APIs are `fdomain_create()` and `fdomain_destroy()`.

## Control Flow

Front-end drivers reserve I/O resources and call `fdomain_create()`. The core identifies the chip from ID registers, resets the bus, verifies loopback, allocates a `Scsi_Host`, initializes private state, requests the IRQ, registers the SCSI host, and starts scanning. Commands enter through `fdomain_queue()`, which initializes per-command phase state, records the current command, idles the bus, writes the host ID bit, enables arbitration interrupts, and returns.

Interrupts are acknowledged in `fdomain_irq()` by disabling adapter interrupts and scheduling `fdomain_work()`. Work runs under the host lock and implements the SCSI phase machine: arbitration completion, target selection, command out, data in/out FIFO setup, status in, message in/out, and command completion. FIFO transfers use scatter-gather atomic mappings and update residual counts. On command complete, it sets SCSI status/host/message bytes, idles the bus, calls `scsi_done()`, and clears `cur_cmd`.

Abort and host reset are simple: abort idles the bus and completes the current command with `DID_ABORT`; reset pulses SCSI reset. Destroy cancels work, removes the SCSI host, frees IRQ, and drops the host reference. Resume reinitializes the adapter with `fdomain_reset()`.

## Dependencies

This file depends on interrupt, delay, PCI type tests, workqueue, SCSI command/device/host APIs, BIOS geometry helpers, and register definitions from `fdomain.h`. It uses port I/O primitives such as `inb()`, `outb()`, `inw()`, `insw()`, and `outsw()`.

## Integration Points

- `fdomain_isa.c` and `fdomain_pci.c` call `fdomain_create()` and `fdomain_destroy()` after bus-specific probe/resource handling.
- The SCSI midlayer calls the host template callbacks for queueing, abort, reset, and BIOS geometry.
- The Linux PM path can call the resume hook exported through `FDOMAIN_PM_OPS` in `fdomain.h`.

## Risks

- The driver supports only one outstanding command (`can_queue = 1`), so `cur_cmd` assumptions and host locking are central to correctness.
- Hardware phase handling is timing-sensitive; selection retries and FIFO thresholds can affect old devices differently.
- The comment notes aborts are not robust, and abort completes the current command directly after idling the bus.
- FIFO transfer code subtracts residuals based on hardware count and scatter-gather mapping lengths; bad counts or direction detection could underflow residual or corrupt data.
- `fdomain_host_reset()` resets hardware but does not explicitly complete or clear `cur_cmd`.
- PIO register access assumes the front end has correctly reserved I/O regions and supplied a valid IRQ.

## Test/Build Signals

- Build coverage should compile both ISA and PCI front ends against exported `fdomain_create()`/`fdomain_destroy()` and the PM ops declaration.
- Probe-time signals include chip identification, loopback success, IRQ request, `scsi_add_host()`, and adapter info printed with chip/base/IRQ/SCSI ID.
- Runtime testing should cover command queue/complete, data in/out transfers, abort/reset paths, BIOS geometry calculation, suspend/resume reset, and remove while work is pending.
