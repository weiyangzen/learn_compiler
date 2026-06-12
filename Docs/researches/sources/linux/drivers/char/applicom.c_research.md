# Research: sources/linux/drivers/char/applicom.c

## Purpose
`applicom.c` is the character driver for Applicom Profibus boards. It discovers PCI or parameterized ISA boards, maps their shared memory, brokers mailbox-style request/response traffic through `/dev/ac`, and services board interrupts that wake blocked readers and writers.

## Important APIs and Data Structures
- Per-board runtime state lives in `apbs[]`, which stores physical/MMIO address, send wait queue, IRQ number, and a spinlock.
- Discovery and teardown are `applicom_init()`, `ac_register_board()`, and `applicom_exit()`.
- User I/O entry points are `ac_write()`, `ac_read()`, and `ac_ioctl()`, exposed via a miscdevice named `ac`.
- `do_ac_read()` copies one mailbox from board RAM and issues the corresponding acknowledgement back to the board.
- `ac_interrupt()` handles board interrupts, validates ready flags, clears interrupt bits, and wakes sleeping threads.

## Control Flow
- Init first scans PCI devices matching `applicom_pci_tbl`, enables each one, ioremaps BAR 0, validates the board signature, requests a shared IRQ, and enables board interrupts.
- If no PCI boards are usable and `mem`/`irq` parameters are present, init probes up to four ISA slots by fixed offsets from the supplied base address.
- `ac_write()` expects exactly `sizeof(struct st_ram_io) + sizeof(struct mailbox)` bytes, copies both objects from userspace, waits until the selected board's `DATA_FROM_PC_READY` flag becomes zero, writes the mailbox byte-by-byte into `RAM_FROM_PC`, fills ticket/card routing bytes, and triggers the board interrupt doorbell.
- `ac_read()` blocks on a global wait queue, scans all boards for `DATA_TO_PC_READY == 2`, calls `do_ac_read()` to pull the mailbox and send an acknowledgement, and then copies the combined control/mailbox data back to userspace.
- `ac_ioctl()` implements several board-specific maintenance/inspection commands: dumping RAM I/O state, reading error/version/type/serial info, poking control bytes, resetting/triggering interrupts, and printing driver/board statistics to the kernel log.

## Dependencies
- Depends on miscdevice, PCI probing, shared IRQs, wait queues, spinlocks, userspace copy helpers, and the board memory contract from `applicom.h`.
- Uses byte-wide MMIO reads/writes exclusively because the board does not safely support word accesses.

## Integration Points
- Public userspace interface is the `ac` miscdevice plus ioctl conventions embedded in this file.
- Hardware integration is through board shared memory, ready flags, and interrupt bits; there is no higher-level subsystem abstraction in between.

## Risks
- The protocol is fragile and stateful: many paths check for illegal ready-byte values and count device/read/write errors when board state looks inconsistent.
- Read/write loops sleep on wait queues while coordinating with spinlocks and MMIO state, so races with interrupt handling are central to correctness.
- The ioctl interface is numeric and ad hoc rather than self-describing, which makes compatibility and auditing harder.
- Cleanup unmaps board memory and frees IRQs, but the driver keeps no per-open state beyond blocking waits, so forced teardown during active I/O is sensitive.

## Test/Build Signals
- Runtime probe logs show whether PCI or ISA boards were found, their memory/IRQ assignments, and PROM/version/serial info.
- Successful registration of miscdevice `ac` is the primary bring-up signal.
- There are no tests in this file; validation is mostly operational, through successful mailbox transfers and clean interrupt-driven wakeups without incrementing error counters.
