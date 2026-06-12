# Research: sources/linux/drivers/gpib/include/gpib_types.h

## Purpose
This header defines the core in-kernel data structures that connect gpib_common, board drivers, descriptors, status/event queues, and pseudo-interrupt polling.

## Important APIs/data structures
`struct gpib_board_config` carries attach-time configuration including firmware, I/O base, MMIO base, IRQ, DMA, PCI bus/slot, device path, and serial number. `struct gpib_interface` is the board driver callback table for attach/detach, read/write/command, controller state, line control, EOS, polling, status updates, addressing, serial poll, timing, and capability flags. `struct gpib_board` stores the active board interface, buffers, status bits, wait queues, locks, timers, private data, addressing, timeout, event queue, pseudo IRQ, and board config. Additional structs define event queues, status-byte queues, descriptors, per-file private state, and registered interface list entries.

## Control flow
The header provides initializers for `gpib_event_queue` and `gpib_pseudo_irq`; otherwise it defines state that other code mutates. User operations enter gpib_common, lock/update `struct gpib_board`, and dispatch through `struct gpib_interface` into board-specific implementations.

## Dependencies
When `__KERNEL__` is set it includes Linux GPIB UAPI, atomic, device, mutex, wait queue, scheduler, timer, and interrupt headers. It references gpib_common constants such as `GPIB_MAX_NUM_BOARDS` and status bits from `<linux/gpib.h>`.

## Integration points
All listed board drivers allocate or populate `board->private_data`, implement a `struct gpib_interface`, and manipulate `board->status`, `board->wait`, `board->spinlock`, and addressing/timeout fields. NEC7210 and TMS9914 libraries consume the same structures to provide reusable controller behavior.

## Risks
`struct gpib_interface` is a large contract with optional callbacks; missing or inconsistent callbacks can cause feature gaps at runtime. `struct gpib_board` mixes long-lived synchronization, hardware state, per-open descriptor lists, and timeout state, so lock ordering must be respected. Several bitfields encode capabilities and mutable state, making ABI-like changes risky across drivers.

## Test/build signals
The strongest build signal is successful compilation of gpib_common and every board driver using this header. Runtime validation includes attach/detach, concurrent open/close, timeout wakeups, event queue push/pop, descriptor lifecycle, and board callback dispatch across read/write/control operations.
