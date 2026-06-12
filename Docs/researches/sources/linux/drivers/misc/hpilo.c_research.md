# Research: sources/linux/drivers/misc/hpilo.c

## Purpose
Implements the HP iLO management processor character driver. It maps PCI BARs, creates per-channel device nodes, allocates channel control blocks, exchanges packets through hardware-shared FIFOs, and wakes readers from doorbell interrupts.

## Important APIs/Data Structures
Core structures come from `hpilo.h`: `struct ilo_hwinfo`, `struct ccb_data`, `struct ccb`, and `struct fifo`. Important functions include FIFO helpers, `ilo_ccb_setup/open/verify/close`, file operations `ilo_open`, `ilo_close`, `ilo_read`, `ilo_write`, `ilo_poll`, IRQ handler `ilo_isr`, PCI probe/remove, and module init/exit.

## Control Flow
Module init registers class, char-device region, and PCI driver. Probe clamps `max_ccb`, reserves a device range, enables PCI, maps MMIO/shared RAM/doorbells, requests a shared IRQ, enables interrupts, adds a cdev, and creates `hpilo!d%dccb%d` nodes. Open either creates a new CCB in the selected slot or shares an existing non-exclusive one. Read dequeues receive packets with retry sleeps; write dequeues a send packet, copies user data, enqueues it, and rings the doorbell. IRQ reads pending doorbell bits, marks reset channels if needed, wakes matching wait queues, and clears handled bits.

## Dependencies
Depends on PCI, coherent DMA, cdev/class APIs, shared IRQs, wait queues, poll, spinlocks, MMIO accessors, and user-copy helpers.

## Integration Points
Binds HP/Compaq PCI IDs except blacklisted subsystem IDs. Userspace interacts through created character nodes; hardware consumes CCBs in mapped shared RAM and doorbell apertures.

## Risks
Lock ordering is documented in `hpilo.h` and must be preserved. Shared FIFO state is hardware-owned and sensitive to bitfield mistakes. Device reset marks channels unusable until close/reopen. Probe intentionally avoids `pci_disable_device()` on remove due shared interrupt-line issues with a USB function. Device node creation errors are logged but do not unwind.

## Test/Build Signals
Build requires PCI and char-device support. Runtime signals include successful PCI BAR mapping, cdev node creation, open verify dequeuing a send packet, readable poll wakeups after IRQs, clean close handshake, and reset returning `-ENODEV` to active channels.
