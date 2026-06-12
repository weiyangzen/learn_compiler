# Research: sources/linux/drivers/scsi/aacraid/rx.c

## Purpose

`rx.c` implements the RX/i960 miniport used by many legacy AAC adapters and reused by RKT and NARK wrappers. It provides register-level interrupt handling, synchronous mailbox commands, adapter notifications, health checks, FIB delivery for producer and message modes, reset, register mapping, communication selection, and common RX initialization.

## Important APIs and Data Structures

- Interrupt handlers: `aac_rx_intr_producer` and `aac_rx_intr_message`.
- Register control: `aac_rx_disable_interrupt`, `aac_rx_enable_interrupt_producer`, `aac_rx_enable_interrupt_message`, `rx_sync_cmd`, `aac_rx_notify_adapter`, `aac_rx_interrupt_adapter`, and `aac_rx_start_adapter`.
- Adapter state APIs: `aac_rx_check_health`, `aac_rx_restart_adapter`, `aac_rx_select_comm`, `_aac_rx_init`, and `aac_rx_init`.
- Delivery APIs: `aac_rx_deliver_producer` for legacy producer queues and `aac_rx_deliver_message` for inbound hardware message queues.
- Main data structures include `struct aac_dev`, `struct rx_registers`, `dev->IndexRegs`, `struct fib`, `struct aac_queue`, adapter mailbox registers, doorbell registers, and RX monitor/status bits.

## Control Flow

`aac_rx_init` installs RX ioremap and communication-selection callbacks before calling `_aac_rx_init`. The common initializer maps the BAR, assigns `rx_sync_cmd`, checks and possibly restarts the adapter, waits for `KERNEL_UP_AND_RUNNING`, installs adapter operation callbacks, starts in producer communication long enough to clear and enable interrupts, calls `aac_init_adapter`, switches to the negotiated communication interface, enables MSI if requested, registers the interrupt handler, enables interrupts, and sends the init structure address with `aac_rx_start_adapter`.

Producer-mode interrupts read OISR and outbound doorbells, then dispatch firmware printf, adapter command-ready events to `aac_command_normal`, and response-ready events to `aac_response_normal`. Message-mode interrupts drain `MUnit.OutboundQueue`, decode AIF and fast-response bits, convert handles to FIB indexes, and call `aac_intr_normal`; if the AIF cannot be queued, the index is pushed back to the outbound queue and a response-ready doorbell is raised.

Synchronous commands write command and parameters to mailboxes, clear doorbells, mask interrupts, ring inbound doorbell 0, poll outbound doorbell 0 up to 30 seconds, read return mailboxes, clear the doorbell, and restore interrupts. Reset uses firmware reset commands or the alternate reserved register method, waits for startup, and extends `startup_timeout` after reset.

## Dependencies

This file depends on Linux PCI, interrupt, DMA, delay, time, and SCSI host APIs. It depends on common queue/FIB processing from `commsup.c` and `dpcsup.c`, including `aac_queue_get`, `aac_response_normal`, `aac_command_normal`, `aac_intr_normal`, `aac_printf`, and `aac_init_adapter`. It depends on RX register access macros and status/doorbell constants from `aacraid.h`.

## Integration Points

- `linit.c` selects `aac_rx_init` for many legacy cards and also reaches `_aac_rx_init` through `rkt.c` and `nark.c`.
- `commsup.c` sends classic FIBs through whichever delivery function `aac_rx_select_comm` installs.
- `dpcsup.c` provides the actual normal queue and message completion processing called by RX interrupts.
- Reset recovery in `commsup.c` calls `dev->a_ops.adapter_restart`, which points to `aac_rx_restart_adapter`.
- The adapter init path relies on `aac_init_adapter` to allocate shared communication areas before RX starts firmware with the init structure address.

## Risks

- RX supports both producer and message communication modes; the selected interrupt handler and delivery function must match `dev->comm_interface`.
- `aac_rx_deliver_message` busy-waits for inbound queue availability with a long loop and can return `-ETIMEDOUT`, so callers must handle delivery failure.
- Health checking may allocate DMA buffers to retrieve POST results when the kernel panic status format is not directly encoded.
- Reset behavior depends on firmware option bits and special return values such as `0x3803000F`; unsupported reset paths return errors that drive higher-level recovery.
- Interrupt masking is temporarily changed during sync commands; restoring the correct mask through `aac_adapter_enable_int` is required to resume normal I/O.

## Test and Build Signals

Build signals include valid RX register accessors and adapter operation prototypes. Runtime signals include successful probe in both producer and message modes, working firmware printf handling, normal response completion under I/O, AIF queueing, successful mailbox sync commands, MSI and shared IRQ paths, adapter restart after panic or init reset, and clean use through RKT/NARK wrappers.
