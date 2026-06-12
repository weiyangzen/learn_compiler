# Research: sources/linux/drivers/net/ethernet/brocade/bna/bfa_ioc.h

## Purpose
`bfa_ioc.h` declares the IOC interface, state, mailbox transport, DMA helpers, hardware abstraction hooks, notification mechanism, and flash helper API for the BNA driver. IOC is the firmware-control core that boots firmware, exchanges mailbox messages, monitors heartbeat, and coordinates failure recovery.

## Important APIs/data structures
- Timing constants define IOC, hardware semaphore, heartbeat, and poll intervals.
- `struct bfa_pcidev`, `struct bfa_dma`, and `struct bfa_ioc_regs` describe PCI identity, DMA memory, and mapped hardware registers.
- `struct bfa_mbox_cmd` and `struct bfa_ioc_mbox_mod` implement queued mailbox commands and message-class handlers.
- `struct bfa_ioc_cbfn` and `struct bfa_ioc_notify` define driver callbacks and secondary module notifications.
- `struct bfa_iocpf` and `struct bfa_ioc` hold the IOC/port-function FSMs, timers, PCI data, stats, DMA attribute buffer, mailbox module, hardware interface, ASIC/mode data, and capability state.
- `struct bfa_ioc_hwif` abstracts ASIC-specific register mapping, firmware locking, synchronization, state access, and failure notification.
- Public APIs cover attach/detach, PCI init, memory sizing/claim, enable/disable, ISR handling, state checks, mailbox queue/registration, notifications, firmware version access, MAC access, debug trace retrieval, timer callbacks, firmware-image chunks, and flash operations.

## Control flow
Drivers attach IOC state, initialize PCI/hardware identity, claim DMA memory, then enable the IOC. Mailbox users register handlers by firmware message class and queue commands through the IOC mailbox engine. Timer callbacks drive IOC timeouts, hardware semaphore waits, port-function timeouts, and heartbeat checks. Flash operations use IOC mailbox transport and fail through IOC notifications.

## Dependencies
The header includes `bfa_cs.h`, `bfi.h`, and `cna.h`. It depends on Linux timers, lists, MMIO pointers, endian helpers, PCI constants, BFI mailbox structures, firmware image helpers, and BFA status/definition headers brought in transitively.

## Integration points
`bfa_ioc.c` implements most declarations. `bfa_ioc_ct.c` supplies CT/CT2 hardware-interface functions. `bfa_cee.c`, `bfa_msgq.c`, and other BNA modules register mailbox handlers and IOC notifications. The Linux-facing `bnad` code uses IOC lifecycle callbacks to coordinate netdev readiness and failure recovery.

## Risks
The public structure exposes many internals, so modules can accidentally couple to FSM, timer, or DMA details. Mailbox queueing is documented as caller-serialized. DMA address helpers write big-endian firmware fields, so misuse can corrupt firmware requests. Hardware-interface function pointers must be set by PCI init before IOC operations.

## Test/build signals
Build signals include successful compilation and linkage with `bfa_ioc.c`, `bfa_ioc_ct.c`, flash users, and CEE/message-queue users. Runtime signals include IOC enable/disable callbacks, heartbeat monitoring, mailbox completions by class, firmware trace retrieval, correct operational/disabled state checks, and flash read/update/query callback completion.
